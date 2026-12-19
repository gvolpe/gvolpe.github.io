---
title:  "NixOS Homelab: a year in review"
date:   2026-12-19 08:40:00
tags: ["cloud", "nixos", "security"]
featured: true
comments: true
---

What started as a relatively easy task of self-hosting a few services has become a much more complex operation over time, quickly aggravated by the rapid evolution of AI tools and their malicious use. All in all, it's been a wild year managing my NixOS servers!

If you're considering self-hosting in this AI era, think twice. More often than not, you'll be focusing on security patches instead of working on features, which actually sucks (I hate all of the AI users using it for the wrong purposes while burning the world 🤬).

On the bright side, you'll learn a lot about securing your servers to avoid getting hacked --- or at least make it as hard as possible, because unfortunately no online server is 100% safe.

## Security

The year 2026 has seen a record number of [+100k vulnerabilities (CVEs)](https://securityvulnerability.io/stats) --- +12k of them classified as critical 🚨

- [CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): Linux Kernel critical "use-after-free" vulnerability (severity score of 9.8!) affecting IPv4 TCP connection handling.
- [CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Nginx memory corruption vulnerability (severity score of 9.2 in version 4.0) in HTTP/2 flow control.

These were the ones that required my immediate attention, but all of it has inevitably led me to do much more.

### SSH access

Having a look at the journal logs of my servers, which initially had SSH port 22 open to the public Internet, I've noticed multiple automated unauthorized access attempts. Luckily, none of them seem to have succeeded, but it has got me even more paranoid than usual.

{{< quote emoji="🚨" title="SSH unauthorized access attempts" >}}
The most frequently targeted usernames were <b>root</b> (417,125 failures), <b>admin</b> (42,659), <b>ubuntu</b> (28,098), and <b>user</b> (13,817). The more unusual names included <b>solana</b> (7,945), <b>wallet</b> (6,786), <b>solv</b> (4,884), as well as <b>hyperchain</b>, <b>avalanche</b>, and <b>sysupdate</b>. </br></br>

The most prolific source in these records was <a href="https://www.abuseipdb.com/check/195.178.110.30" target="_blank">195.178.110.30</a> with 26,994 failed-password entries. Several addresses in the <b>45.148.10.*</b> range each accounted for roughly 16,000–18,000. It is all consistent with automated guessing.
{{< /quote >}}

All these were unsuccessful because only the configured SSH keys were authorized to authenticate.

```nix
{
  users.users.sysadmin = {
    isNormalUser = true;
    linger = true;
    extraGroups = [ "wheel" "systemd-journal" ];
    openssh.authorizedKeys.keys = cfg.external.sshkeys ++ [
      config.keys.aorus.full
      config.keys.thinkpad.full
    ];
  };
}
```

However, after seeing all these unauthorized access attempts, I disabled interactive and password authentication.

```nix
{
  services.openssh = {
    enable = true;
    openFirewall = false;
    settings = {
      PasswordAuthentication = false;
      PermitRootLogin = "no";
      KbdInteractiveAuthentication = false;
    };
  };
}
```

I also rotated my two main SSH keys, even though I didn't find any proof that they had been compromised; better safe than sorry.

### Deny all

Most of my services and domains are now only available within the Tailscale network mesh (tailnet) for enhanced security. For instance, all my Homepage dashboards are exposed under `https://${hostname}.gvolpe.com`. However, the DNS only resolves to the tailnet IPv4 address, so without an authorized Tailscale connection, these are inaccessible to the public.

```nix
{
  services.tailscale = {
    enable = true;
    extraSetFlags = [ "--ssh=false" ];
  };

  networking.firewall.interfaces.tailscale0.allowedTCPPorts = [ 22 ];
}
```

Moreover, I also hardened what every machine can access while on Tailscale via the use of [policy grants](https://console.tailscale.com/admin/acls/visual/general-access-rules). 

```json
{
  "grants": [
    {
      "src": ["aorus", "thinkpad"],
      "dst": ["metropolis", "ectogenesis", "lotus", "cubi"],
      "ip": ["tcp:22"]
    },
    {
      "src": ["aorus", "thinkpad", "samsung-s23"],
      "dst": ["metropolis", "ectogenesis", "lotus", "cubi"],
      "ip": ["tcp:443"]
    },
    {
      "src": ["metropolis", "ectogenesis"],
      "dst": ["cubi"],
      "ip": ["tcp:22"]
    }
  ]
}

```

Devices that require access to other machines via SSH (for Borg backups) or HTTPS (API access) need to make that explicit.

### Proxy filters

Besides the many unsuccessful attempts at gaining SSH access, I also noticed errors coming from my analytics server powered by [Umami](https://umami.is/), caused by automated scanners that probe common endpoints trying to gain unauthorized access. 

In this case, it was Umami's [Next.js](https://nextjs.org/) server that I had to fix by filtering out this kind of requests at the proxy level (Nginx).


{{< quote emoji="🔬" title="Probing APIs" >}}
The burst at 18:49 UTC on December 12 came from <a href="https://www.abuseipdb.com/check/31.39.133.55" target="_blank">31.39.133.55</a>, identifying itself as:

<ul><b>Mozilla/5.0 (compatible; EnvScanner/2.0)</b></ul>

It probed <b>/</b>, <b>/_next/data</b>, <b>/api/action</b>, <b>/api/revalidate</b>, <b>/server-action</b>, and other paths in rapid succession — consistent with automated internet scanning.

Earlier bursts came from <b>43.133.245.224</b>, <b>185.241.208.56</b>, and <b>161.35.178.201</b>.
{{< /quote >}}

Furthermore, I added rate-limiting support at the proxy level for all the authentication endpoints exposed on the Internet. Registrations are disabled, but the login APIs could be easily abused otherwise.

```nix
{ config, ... }:

let
  cfg = config.services.immich;
in
{
  services.nginx = {
    enable = cfg.enable;
    commonHttpConfig = ''
      map "$request_method:$uri" $immich_login_key {
        default "";
        ~*^POST:/api/auth/login/?$ $binary_remote_addr;
      }
      limit_req_zone $immich_login_key zone=immich_login:1m rate=5r/m;
    '';
    virtualHosts."${config.host.domain}" = {
      addSSL = true;
      enableACME = true;
      locations = {
        "/" = {
          proxyPass = "http://127.0.0.1:${toString cfg.port}";
          proxyWebsockets = true;
          extraConfig = ''
            limit_req zone=immich_login burst=5 nodelay;
            limit_req_status 429;

            proxy_read_timeout 30m;
            proxy_send_timeout 30m;
            send_timeout 30m;
          '';
        };
      };
    };
  };
}
```

This is also complemented by [fail2ban](http://www.fail2ban.org) to actually ban malicious IP addresses.

```nix
{
  services.fail2ban = {
    enable = true;
    maxretry = 5;
    bantime = "10m";
    bantime-increment = {
      enable = true;
      maxtime = "1h";
    };
    jails = { ... };
  };
}
```

I've been considering Cloudflare's DDoS and WAF protections as well, but it requires migrating all my DNS entries at once. Partial migrations are not possible for the same domain with multiple sub-domains, but it remains on my to-do list.

### Systemd isolation

All my services on NixOS run as systemd units, which have a lot of [sandboxing](https://wiki.archlinux.org/title/Systemd/Sandboxing) options to prevent attackers from gaining privileged access, but you need to invest the time in analyzing each of your services, as not all of them would work with the same settings.

This is something I've started working on with some of my services, though it is very time-consuming. I highly recommend [Hardening NixOS After I Got Hacked](https://lantian.pub/en/article/modify-computer/hardening-nixos-after-i-got-hacked.lantian) by Lan Tian, who dives deep into this topic after having to face our worst fear as sysadmins.

## Monitoring
 
I was previously only notified about errors on my servers via a Telegram Bot, but any hacking attempts would have gone through without me noticing until I had time to connect to my servers and manually check the journal logs for anything suspicious.

So I built a few customized instances of [Homepage](https://gethomepage.dev/) dashboards for all my servers that constantly monitor their health: errors, warnings, and anything remotely suspicious would be reported in high-contrast colors, which I can keep an eye on even from my mobile phone.

{{< quote emoji="🤘" title="VPS naming fun fact">}}
All my virtual servers are named after progressive rock/metal songs 🎸
{{< /quote >}}

Here's the gist of my dashboards' configuration that leverages the Homepage NixOS module.

```nix
{
  services.homepage-dashboard = {
    inherit services widgets;
    enable = true;
    listenPort = 3001;
    allowedHosts = "${domain},localhost:${toString port},127.0.0.1:${toString port}";
    settings = {
      title = config.networking.hostName;
      description = "Systemd service health and journal warnings / errors (last 24 hours)";
    };
    customCSS = builtins.readFile ./custom.css;
    customJS = builtins.readFile ./custom.js;
  };
}
```

Besides the custom CSS and JS files, all the services use the [Custom API widgets](https://gethomepage.dev/widgets/services/customapi) to poll data from the journal logs.

### Cubi

This is a physical Mini PC (MSI Cubi 5) I run at home, where all the data backups are replicated to.

![cubi](../../images/homelab/cubi.png)

I also run Jellyfin to access local media (movies, TV shows, etc) from my TV, and a few Immich apps to showcase family photos on a few tablets used as digital portraits.

### Ectogenesis

This is a cost-optimized VPS running on [Hetzner Cloud](https://www.hetzner.com/cloud/) with enough resources to host multiple services.

![ectogenesis](../../images/homelab/ectogenesis.png)

Showing some of the errors and warnings I had on the dashboard to appreciate the different colors. Having to look at them made my OCD finally deal with the problems so all I have now is a pretty green dashboard ✅

### Lotus

My latest acquisition on Hetzner Cloud running on ARM64, which I don't yet have any use for 😅! Still, I needed a new machine to name after [this song](https://www.youtube.com/watch?v=AWmPK8CnZMg) was released --- just in case [this other favorite song](https://www.youtube.com/watch?v=qLSh0E0Rikc) of mine wasn't enough.

![lotus](../../images/homelab/lotus.png)

Although this isn't really used yet, bots are already trying to hack into it. It's insane! 🤯 As you can observe, the Nginx widget reports thousands of blocked access attempts, which correspond to a variety of IP addresses and hosts.

| Client IP | Requested host | Reason blocked |
|-----------|----------------|----------------|
| 185.242.226.16 | 204.168.159.203 | Denied by the Tailscale-only access rule |
| 93.158.100.184 | static.203.159.168.204.clients.your-server.de | Same access restriction |
| 104.22.118.83, 104.22.24.141, 104.22.216.2 | www.arido.dev | Unknown hostname reached lotus’s default virtual host; access denied |
| 43.130.14.245 | 204.168.159.203 | Denied by the Tailscale-only access rule |
| 24.199.87.213 | No HTTP Host available | Two malformed TLS handshakes rejected for an invalid maximum-fragment-length value |

I solved this problem by only allowing ports 80 and 443 on the Tailscale network:

```nix
{
  networking = {
    hostName = "lotus";
    useDHCP = true;
    firewall.interfaces.tailscale0.allowedTCPPorts = [ 80 443 ];
  };
}
```

But it's not something I can do on every server; thus, Nginx remains the first line of defense in such cases.

### Metropolis

My first VPS on Hetzner that got me into all of this with the main goal of self-hosting [Immich](../immich-photos) and its dependencies.

![metropolis](../../images/homelab/metropolis.png)

You can see both Nginx and Fail2ban are busy blocking bots probing API endpoints 😏 It's all so bizarre and annoying that I ended up implementing [permanent bans](https://fail2ban.dev/config/recidive) for repeat offenders as well.

```nix
{
  fail2ban.jails.immich-hosts-permanent = lib.mkIf cfg.enable {
    settings = {
      filter = "recidive[logtype=journal, _jailname=immich-hosts]";
      backend = "systemd";
      findtime = "30d";
      maxretry = 4;
      bantime = -1;
      "bantime.increment" = false;
    };
  };
}
```

I'm hoping all this nonsense stops some day; don't really wanna force my family into using Tailscale to access their photos 😵

## Upgrades

Multiple upgrades have been deployed over the past year, which usually happens after running `nix flake update` and getting the latest set of packages from the `nixos-unstable` channel of `nixpkgs` --- or [tack update](https://docs.manic.systems/tack/basic.html) in my case.

Given that all my servers share the same nix flake, I have to deploy and test them properly before calling that task done. Building the NixOS configurations alone is not enough without integration tests (which I don't yet have 🙈).

### Immich + S3QL

Upgrading Immich has always been the most delicate task, especially when there are breaking changes that require data migrations (Redis, Postgres). On top of that, the non-standard S3QL filesystem adds to the management complexity of it all.

![immich-versions](../../images/homelab/immich-versions.png)

Nonetheless, all updates have gone through without major hurdles (just a few warnings here and there).

The S3QL filesystem now runs on the latest version (including [this fix for pooled connections](https://github.com/s3ql/s3ql/pull/476) that previously had my dashboard yellow with warnings) and its automated (un)mounting processes that run daily during the maintenance window are working better than ever.

Other standard upgrades worth mentioning are [Atuin](https://atuin.sh), [Vaultwarden](https://vaultwarden.com), [Remark42](https://remark42.com) and [ntfy](https://ntfy.sh).

## Migrations

Most of the time, upgrading PostgreSQL to newer versions requires re-indexing some of the tables and indices when encountering a *collation version mismatch* warning.

Immich can sometimes introduce [breaking changes](https://github.com/immich-app/immich/discussions?discussions_q=label%3Achangelog%3Abreaking-change+sort%3Adate_created) that may require database migrations and require special attention. Fortunately, most of the big upgrades have gone through without any major issues.

### mc -> rclone

Perhaps the most notable migration has been the one from [MinIO Client](https://github.com/minio/minio) over to [rclone](https://rclone.org/) due to its repository archival and subsequent [removal from nixpkgs](https://github.com/nixos/nixpkgs/issues/490996); as it has become the standard with abandoned and unmaintained packages.

The relevant change was replacing this bit:

```nix
mc mirror ${cfg.buckets.main} ${cfg.buckets.replica} \
   --overwrite --remove --retry --summary
```

With this new command:

```nix
rclone sync ${cfg.buckets.main} ${cfg.buckets.replica} \
   --checksum --metadata --retries 3 \
   --stats 1m --stats-one-line --stats-log-level NOTICE
```

Which has been working great so far. The `overwrite` option is no longer needed due to some core changes I've made to the S3QL (un)mounting process management. It all works way faster than ever before now!

In fact, the entire Immich daily backup management job now runs under 15 minutes for ~750 GB of data! ⚡

1. Stop Immich: **~0s**.
2. Dump and archive PostgreSQL: **34s**.
   - `8.95 GB` archived · `9` files.
   - `15.39 MB` added after deduplication.
3. Borg media backup: **11m 57s**.
   - `744.32 GB` archived · `323,619` files.
   - `55.81 MB` added after deduplication.
4. Clean S3QL unmount: **13s**.
   - `54` metadata blocks uploaded.
5. S3 bucket mirror: **1m 35s**.
   - `59.325 MiB` transferred.
6. Monthly fsck if due: **~0s** (skipped).
7. Restore S3QL mount and Immich: **2s** (no retries).

Given its sequential nature, I think this is a pretty good number already 😊

## Closing remarks

There's no denying these are challenging times for self-hosting. However, trying to see the glass half full, being forced out of my comfort zone to improve my skills in general web and server security is never a bad thing.

What do you think about the current state of affairs? Let me know in the comments below 👇

Best,
Gabriel.
