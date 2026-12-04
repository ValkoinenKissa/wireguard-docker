# wireguard-docker

Self-hosted WireGuard VPN deployed with Docker Compose, using [wg-easy](https://github.com/wg-easy/wg-easy) v15 for VPN and peer management, and [Caddy](https://caddyserver.com/) as a reverse proxy for HTTPS administration.

Designed for **split tunneling**, allowing remote clients to access private networks without routing their regular Internet traffic through the VPN.

## Architecture

| Service | Purpose |
|---|---|
| `wg-easy` | WireGuard server and web-based peer management. |
| `caddy` | HTTPS reverse proxy for the administration interface. |

Both containers share a single Docker bridge network.

| Network | Default subnet | Purpose |
|---|---|---|
| `proxy` | `172.30.0.0/24` | Communication between Caddy and wg-easy. |

### Network flow

- WireGuard: UDP `51820`.
- wg-easy administration: TCP `51821` (internal only).
- Caddy: TCP `443`.
- Caddy proxies requests to `wg-easy:51821` over the Docker network.
- The administration interface is not directly published.
- WireGuard and Caddy data are stored in persistent Docker volumes.

```mermaid
flowchart TD
    Internet --> Router[Router / Firewall]
    Router -->|UDP 51820| Host[Linux Docker Host]

    subgraph Docker["Docker Environment"]
        subgraph Proxy["Proxy network · 172.30.0.0/24"]
            Caddy["Caddy · HTTPS 443"]
            WG["wg-easy · UDP 51820 / TCP 51821"]
            Caddy -->|HTTP 51821| WG
        end
    end

    Host --> Caddy
    Host --> WG
    WG --> LAN[Private LAN]
    Client[Remote VPN Client] -->|WireGuard tunnel| Router
```

## Requirements

- Linux host with WireGuard kernel support.
- Docker Engine and Docker Compose v2.
- Static or DHCP-reserved LAN address.
- Publicly reachable IPv4 address or equivalent endpoint.
- UDP port `51820` forwarded to the Docker host.
- Internal DNS record for the administration hostname.

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd wireguard-docker
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Description |
|---|---|
| `SERVER_LAN_IP` | Private IP address of the Docker host. |
| `WG_PUBLIC_PORT` | Host UDP port mapped to WireGuard. |
| `CADDY_FQDN` | Administration hostname. |
| `CADDY_HTTPS_PORT` | Host HTTPS port. |
| `PROXY_SUBNET` | Docker bridge subnet. |
| `WG_PROXY_IP` | Static IP of wg-easy on the proxy network. |
| `CADDY_DOCKER_IP` | Static IP of Caddy on the proxy network. |

Ensure the Docker subnet does not overlap with your LAN, VPN client networks or other Docker networks.

### 3. Prepare the host kernel

WireGuard uses the Linux kernel of the Docker host.

Check module availability:

```bash
sudo modinfo wireguard
```

Load the module:

```bash
sudo modprobe wireguard
```

Enable automatic loading at startup:

```bash
echo wireguard | sudo tee /etc/modules-load.d/wireguard.conf
```

Verify:

```bash
lsmod | grep wireguard
```

The module is loaded on the host. The container therefore does not require `SYS_MODULE` or a `/lib/modules` bind mount.

### 4. Configure internal DNS

Create an internal DNS record pointing the administration hostname to the Docker host.

Example:

```text
wg-admin.example.internal  A  10.0.0.229
```

Ensure LAN and VPN clients can resolve this hostname.

### 5. Deploy

Validate the Compose configuration:

```bash
docker compose config --quiet
```

Pull images and start the services:

```bash
docker compose pull
docker compose up -d
```

Check service status:

```bash
docker compose ps
```

### 6. Trust the Caddy root certificate

Caddy uses its internal certificate authority (`tls internal`).

Extract the root certificate:

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./root.crt
```

Install `root.crt` in the trusted root certificate store of authorized client devices.

**Never distribute the CA private key.** Keep the `caddy_data` volume persistent.

### 7. Access the administration interface

Open:

```text
https://wg-admin.example.internal
```

Replace the example hostname with the value configured in `CADDY_FQDN`.

Create VPN peers through the wg-easy interface and import their configurations into the WireGuard application.

## TLS configuration

Caddy's `config/Caddyfile`:

```caddyfile
{$CADDY_FQDN} {
    tls internal
    reverse_proxy wg-easy:51821
}
```

Caddy issues certificates using its own internal CA. Public DNS records, Let's Encrypt and external certificate automation are not required.

Authorized clients must trust the Caddy root certificate.

## Client configuration

For split tunneling, configure `AllowedIPs` to include only the networks reachable through the VPN.

Example:

```ini
AllowedIPs = 10.0.0.0/24
```

Avoid `0.0.0.0/0` unless full-tunnel routing is intended.

If using internal DNS, configure the VPN clients to use the internal DNS server and ensure its address is reachable through the tunnel.

## Router and firewall

The only required public port forwarding rule is:

| Protocol | External port | Internal address | Internal port |
|---|---:|---|---:|
| UDP | 51820 | `<SERVER_LAN_IP>` | 51820 |

Do not forward:

- TCP `51821`: wg-easy administration.
- TCP `443`: Caddy administration.
- TCP `80`: Not required.

Restrict TCP `443` to trusted LAN and VPN clients using host firewall rules. Restrict internal DNS access to trusted networks.

## Security considerations

- WireGuard encrypts VPN traffic.
- Caddy provides HTTPS using its internal CA.
- Keep `INSECURE=false` in wg-easy.
- `TRUSTED_PROXIES` must contain the actual Caddy IP.
- Caddy communicates with wg-easy over HTTP inside the Docker bridge network.
- Keep the administration interface private.
- Do not commit `.env`, private keys, client configurations or QR codes.
- Back up persistent volumes before upgrades.
- Review wg-easy release notes before updating.

## Maintenance

Check services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f wg-easy
docker compose logs -f caddy
```

Inspect WireGuard:

```bash
docker exec wg-easy wg show
```

Update images:

```bash
docker compose pull
docker compose up -d
```

Back up the `etc_wireguard` and `caddy_data` volumes. The latter contains the internal CA and issued certificates.

## Repository structure

```text
wireguard-docker/
├── config/
│   └── Caddyfile
├── scripts/
├── .env.example
├── .gitignore
├── compose.yaml
├── LICENSE
└── README.md
```

## License

See [LICENSE](LICENSE).