# 💧 DigitalOcean Droplet — Your Own Linux Server in a Minute

A **Droplet** is a virtual Linux server (VPS) on DigitalOcean. You get root access, a public IP and full control:
host websites, Docker, VPNs, game servers, bots, monitoring — anything that runs on Linux.

*Written December 2026 (current control panel labels, prices, `doctl`).*

Need only to deploy an app from GitHub without managing a server? See
[gde-digitalocean-app](https://github.com/zimindev/gde-digitalocean-app) (App Platform).

---

## ✅ What you get

* Ubuntu, Debian, Fedora, Rocky, AlmaLinux… or a ready **Marketplace** image (Docker, WordPress, LAMP…)
* Public IPv4 (+ IPv6 on request), private **VPC** network between your Droplets
* SSD disk, extra **Volumes** when you need more space
* **Backups** and **Snapshots**
* **Cloud Firewalls** — free, in front of the Droplet
* Free **monitoring** (CPU, RAM, disk, network) and alerts
* Web **Droplet Console** in the browser, if SSH is broken

---

## 💰 Pricing (December 2026)

**Basic (shared CPU), Regular** — enough for sites, bots, small services:

| Slug | Price | RAM | vCPU | SSD | Transfer |
| --- | --- | --- | --- | --- | --- |
| `s-1vcpu-512mb-10gb` | **$4 / mo** | 512 MiB | 1 | 10 GiB | 500 GiB |
| `s-1vcpu-1gb` | **$6 / mo** | 1 GiB | 1 | 25 GiB | 1,000 GiB |
| `s-1vcpu-2gb` | $12 / mo | 2 GiB | 1 | 50 GiB | 2,000 GiB |
| `s-2vcpu-2gb` | $18 / mo | 2 GiB | 2 | 60 GiB | 3,000 GiB |
| `s-2vcpu-4gb` | $24 / mo | 4 GiB | 2 | 80 GiB | 4,000 GiB |
| `s-4vcpu-8gb` | $48 / mo | 8 GiB | 4 | 160 GiB | 5,000 GiB |

**Premium Intel / AMD** (Basic): newer CPUs, NVMe, faster RAM — a bit more expensive.

**Dedicated CPU** — for constant heavy load: CPU-Optimized from $42, General Purpose from $63,
Memory-Optimized from $84, Storage-Optimized from $131 per month.

| Extra | Price |
| --- | --- |
| Backups | +20% of the Droplet price (weekly) or +30% (daily) |
| Snapshots | $0.06 / GB per month |
| Outbound over the allowance | $0.01 / GiB (inbound is free, transfer is pooled across all Droplets) |
| Monitoring, Cloud Firewall, DNS, VPC | free |

* Billed **per second** (min. 60 s), never more than the monthly price.
* ⚠️ A **powered-off Droplet is still billed**. Billing stops only when you **destroy** it
  (take a snapshot first if you want to come back later).

Current prices: [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets)

---

## 🔑 Step 0: SSH key

Log in with a key, not a password.

```bash
ssh-keygen -t ed25519 -C "my-laptop"      # skip if ~/.ssh/id_ed25519 already exists
cat ~/.ssh/id_ed25519.pub                 # copy this line
```

Windows: the same commands in PowerShell (OpenSSH is built in).

Add the key to DigitalOcean: **Settings → Security → Add SSH Key**, or right in the Droplet form (**Add SSH Key**).

---

## 🚀 Step 1: Create a Droplet (control panel)

1. Sign in at [cloud.digitalocean.com](https://cloud.digitalocean.com) → **Create → Droplets**
   (or open [cloud.digitalocean.com/droplets/new](https://cloud.digitalocean.com/droplets/new)).
2. **Choose a datacenter region** — closest to your users (Europe: `fra1`, `ams3`, `lon1`).
3. **Choose an image** → **OS** → **Ubuntu 24.04 (LTS) x64**.
   Tab **Marketplace / Solutions** — ready images like Docker or WordPress.
4. **Choose a Droplet Plan** → **SHARED CPU** → **Basic** → **Regular** → e.g. **$6/mo (1 GB / 25 GB)**.
5. **Authentication** → **SSH Keys** → tick your key.
   (Password works too, but keys are safer.)
6. Recommended options:
   * **Enable automated backups** — for production;
   * **Improved Metrics and monitoring (free)** — tick it.
7. **Additional Options → Startup scripts** — paste [`cloud-init.yaml`](cloud-init.yaml) from this repo
   (user, firewall, fail2ban, auto updates, swap). Put **your** public key into it first.
8. **Finalize Details**: **Hostname** (e.g. `web-1`), **Tags** (`web`), **Project**.
9. Click **Create Droplet**. In ~1 minute you see its **IPv4** address.

> 💡 The button **Create via command line** at the bottom shows the same Droplet as a `doctl` / `curl` command.

---

## 🖥️ Step 2: Connect

```bash
ssh root@YOUR_DROPLET_IP          # without cloud-init
ssh deploy@YOUR_DROPLET_IP        # with cloud-init.yaml from this repo (root login is off)
```

SSH not working? Droplet page → **Access** → **Launch Droplet Console** — a terminal in the browser.

---

## 🛡️ Step 3: Secure the server

`cloud-init.yaml` does all of this on first boot. Manually on a fresh Ubuntu:

```bash
# updates
apt update && apt -y upgrade

# a user instead of root
adduser deploy
usermod -aG sudo deploy
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy

# firewall
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw --force enable

# brute-force protection + automatic security updates
apt -y install fail2ban unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades

# no root and no password logins (check that ssh deploy@IP works first!)
printf 'PermitRootLogin no\nPasswordAuthentication no\n' > /etc/ssh/sshd_config.d/99-hardening.conf
systemctl restart ssh
```

### Cloud Firewall (recommended)

**Networking → Firewalls → Create Firewall**:

* **Inbound Rules**: SSH (22) — only from your IP if it is static; HTTP (80); HTTPS (443)
* **Outbound Rules**: leave all allowed
* **Apply to Droplets**: by tag (`web`) — new Droplets with the tag get the firewall automatically

Blocked traffic never reaches the Droplet and is not billed.

---

## 🌐 Step 4: Domain + website

1. DNS at your provider (or **Networking → Domains** in DigitalOcean):

   | Type | Name | Value |
   | --- | --- | --- |
   | A | `@` | Droplet IPv4 |
   | A | `www` | Droplet IPv4 |

2. Web server with automatic HTTPS — the shortest way is **Caddy**:

   ```bash
   sudo apt -y install caddy
   echo 'mywebsite.com, www.mywebsite.com {
       root * /var/www/html
       file_server
   }' | sudo tee /etc/caddy/Caddyfile
   sudo systemctl reload caddy
   ```

   Or nginx + certbot:

   ```bash
   sudo apt -y install nginx certbot python3-certbot-nginx
   sudo certbot --nginx -d mywebsite.com -d www.mywebsite.com
   ```

> 💡 Need a fixed IP that survives rebuilding the Droplet? **Networking → Reserved IPs** — assign one and point DNS to it.

---

## 🧰 `doctl` — everything from the terminal

```bash
# install: https://docs.digitalocean.com/reference/doctl/how-to/install/
doctl auth init                                          # paste an API token (API → Tokens)

doctl compute region list --format Slug,Name,Available
doctl compute size list --format Slug,PriceMonthly
doctl compute image list-distribution --format Slug,Distribution,Name

doctl compute ssh-key import my-laptop --public-key-file ~/.ssh/id_ed25519.pub
doctl compute ssh-key list                               # key IDs / fingerprints

doctl compute droplet create web-1 \
  --region fra1 \
  --size s-1vcpu-1gb \
  --image ubuntu-24-04-x64 \
  --ssh-keys <key-id-or-fingerprint> \
  --user-data-file cloud-init.yaml \
  --enable-monitoring \
  --tag-names web \
  --wait

doctl compute droplet list --format ID,Name,PublicIPv4,Status
doctl compute ssh web-1 --ssh-user deploy                # ssh by name

doctl compute firewall create --name web \
  --inbound-rules "protocol:tcp,ports:22,address:0.0.0.0/0 protocol:tcp,ports:80,address:0.0.0.0/0 protocol:tcp,ports:443,address:0.0.0.0/0" \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0 protocol:udp,ports:all,address:0.0.0.0/0 protocol:icmp,address:0.0.0.0/0" \
  --tag-names web

doctl compute droplet delete web-1                       # ⚠️ deletes the Droplet and its disk
```

Check the exact image slug with `image list-distribution` — new Ubuntu releases get new slugs.

---

## 💾 Backups, snapshots, resize

| Task | Where |
| --- | --- |
| Automatic backups | Droplet → **Backups** → enable (weekly or daily) |
| Manual snapshot | Droplet → **Snapshots** → **Take Live Snapshot** (power off first for a consistent copy) |
| Restore / new Droplet from snapshot | **Images → Snapshots** → **More → Create Droplet** |
| More CPU/RAM | Droplet → **Resize** (power off). *CPU and RAM only* can be reverted; a bigger disk cannot |
| More disk space | **Volumes** → **Create Volume** → attach to the Droplet |
| Reinstall OS | Droplet → **Destroy → Rebuild** (⚠️ wipes the disk) |

---

## 🧩 Tips

* **$4 Droplet (512 MB)** is fine for a static site or a bot; for Docker / WordPress take **1–2 GB** and add swap.
* Turn on **Improved Metrics** and create alerts: **Monitoring → Create Alert Policy** (CPU > 80%, disk > 90%).
* Never keep secrets in startup scripts — they are visible in the Droplet metadata.
* Lost SSH access? **Launch Droplet Console**, or **Recovery → Boot from Recovery ISO**.
* Before **Destroy** take a snapshot — destroyed Droplets can't be restored.
* Powered off ≠ free: destroy what you don't use.

---

## 📚 More info

* Droplets docs: [docs.digitalocean.com/products/droplets](https://docs.digitalocean.com/products/droplets/)
* Create a Droplet: [how-to/create](https://docs.digitalocean.com/products/droplets/how-to/create/)
* Cloud Firewalls: [products/networking/firewalls](https://docs.digitalocean.com/products/networking/firewalls/)
* `doctl compute`: [reference/doctl/reference/compute](https://docs.digitalocean.com/reference/doctl/reference/compute/)
* Pricing: [digitalocean.com/pricing/droplets](https://www.digitalocean.com/pricing/droplets)
