# road-warrior-vpn

A WireGuard VPN server in Docker, for connecting laptops and phones from anywhere.
All device traffic goes through the server (full tunnel).

## Server setup

Needs a VPS running Ubuntu 24.04. Run these on the VPS as root.

1. Install Docker:

   ```bash
   curl -fsSL https://get.docker.com | sh
   ```

2. Load the kernel modules WireGuard needs, now and on every boot:

   ```bash
   printf '%s\n' wireguard ip_tables iptable_filter iptable_nat > /etc/modules-load.d/wireguard.conf
   modprobe -a wireguard ip_tables iptable_filter iptable_nat
   ```

3. Get the files and start the server:

   ```bash
   git clone https://github.com/Je-re-me/road-warrior-vpn.git
   cd road-warrior-vpn
   cp .env.example .env
   docker compose up -d
   ```

4. If the VPS provider has a firewall, allow inbound UDP 51820 and TCP 22 (SSH).

## Connect a device

**Phone:** install the WireGuard app, then scan the code shown by:

```bash
docker exec -it wireguard /app/show-peer phone
```

**Mac:** install WireGuard from the App Store, copy the config over, and import it:

```bash
scp root@SERVER_IP:road-warrior-vpn/config/peer_laptop/peer_laptop.conf ~/Downloads/
```

Delete the downloaded copy after importing. It contains the laptop's private key.

## Check it works

With the VPN on, `curl -4 https://ifconfig.me` on the laptop should print the VPS's IP.
On the server, this should show a recent handshake:

```bash
docker exec -it wireguard wg show
```

## Manage devices

- **Add:** add a name to `PEERS` in `.env`, then run `docker compose up -d`.
- **Remove (lost or stolen):** delete its name from `PEERS`, run `docker compose up -d`,
  then delete `config/peer_<name>`.

## Update

```bash
docker compose pull && docker compose up -d
```

## Keep private

Never commit `config/` or `.env`. `config/` holds the private key for the server and every device.
