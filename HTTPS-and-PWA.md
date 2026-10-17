PWA support is in [PR #133](https://github.com/ohne-b/twitch-drops-miner/pull/133) and is not in a release yet.

The web dashboard can run as an installed app with its own name and icon. It needs a
trusted HTTPS connection, except on localhost, and stays online-only. Closing it does not
stop the miner. Dashboard login remains optional and off by default.

HTTPS runs on your own machine or homeserver. You do not need to rent a server or make
the dashboard public. The Proxy URL in Settings is for outgoing Twitch and Telegram
connections; it does not set up dashboard HTTPS.

## Choose a certificate

- **LAN only:** use a domain you own, a Let's Encrypt DNS challenge and local DNS pointing
  the hostname to your server's LAN address. This needs no incoming router ports. Follow
  [Certbot's DNS plugin instructions](https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins)
  for your DNS provider. Use an API plugin so renewal can run unattended, and keep its credentials private.
- **Reachable from the internet:** the HTTP challenge below works when the hostname points
  to your server and port 80 reaches Nginx. Only use this route if you intend to allow that access.
- **Local certificates:** a private CA also works if every device trusts it. Clicking through
  a certificate warning does not give the dashboard a trusted HTTPS connection.

Use a hostname such as `drops.example.com`, not a LAN IP, for the Let's Encrypt setup below.
Replace that hostname throughout. The commands assume Debian or Ubuntu and Nginx on the
same machine as the miner.

## Set up Nginx

Keep the miner's Compose port bound to `127.0.0.1:8080:8080`. Add this to its existing
`environment` block, preserving other entries:

```yaml
environment:
  PUBLIC_BASE_URL: https://drops.example.com
```

Use the exact root URL you will open, without a path, query or credentials. Then run
`docker compose up -d`. This setting controls the allowed browser origin and secure
cookies; Nginx supplies HTTPS. The miner does not trust forwarded client-IP headers.

Install Nginx and Certbot:

```bash
sudo apt update
sudo apt install nginx certbot
```

For DNS validation, obtain the certificate using your provider's plugin, then skip to
**Enable HTTPS**. For HTTP validation, first create a certificate-free site at
`/etc/nginx/sites-available/drops-miner`:

```nginx
server {
    listen 80;
    server_name drops.example.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/lib/letsencrypt;
        try_files $uri =404;
    }

    location / {
        return 404;
    }
}
```

Enable just that site, leaving any existing sites alone:

```bash
sudo mkdir -p /var/lib/letsencrypt
sudo ln -s /etc/nginx/sites-available/drops-miner /etc/nginx/sites-enabled/drops-miner
sudo nginx -t
sudo systemctl reload nginx
sudo certbot certonly --webroot -w /var/lib/letsencrypt -d drops.example.com
```

Check the hostname's DNS records and port 80 before requesting the certificate. If it has
an IPv6 record, that address must work too.

## Enable HTTPS

Save
[`nginx.conf.example`](https://github.com/ohne-b/twitch-drops-miner/blob/feat/pwa-dashboard/nginx.conf.example)
as `/etc/nginx/sites-available/drops-miner`, replacing the bootstrap file if you used it.
Change every `drops.example.com` to your hostname, including the certificate paths.
For a DNS-issued certificate, use the paths reported by Certbot.

If you used DNS validation, enable the site now:

```bash
sudo ln -s /etc/nginx/sites-available/drops-miner /etc/nginx/sites-enabled/drops-miner
```

The example forwards normal requests and Socket.IO live updates to the miner. It redirects
HTTP to HTTPS and leaves the certificate challenge path available for renewals.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Open `https://drops.example.com` on the device you will use. There should be no certificate
warning. Check that the dashboard connects and a harmless setting change saves. If others
can reach the address, consider enabling **Settings > Dashboard access**.

## Renewal

Certbot installations normally include scheduled renewal. Check yours:

```bash
systemctl list-timers --all | grep certbot
```

If no timer is present, check the installation's cron job or enable `certbot.timer` when
provided by your package. Add `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx`:

```sh
#!/bin/sh
nginx -t && systemctl reload nginx
```

Make it executable and test renewal, including the reload hook:

```bash
sudo chmod 755 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
sudo certbot renew --dry-run --run-deploy-hooks
```

HTTP validation needs port 80 on future renewals too. DNS validation needs valid provider
credentials. See [Certbot's renewal guide](https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates).

## If installation is unavailable

Check that your browser supports PWA installation, the certificate is trusted and the
dashboard is opened at its configured HTTPS address. An installed dashboard still needs
the server and network connection; it does not keep an offline copy of account data.
