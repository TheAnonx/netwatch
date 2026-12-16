# NetWatch

**English** · [Português](README.md)

**Monitor your Linux computer's network activity in real time, right in the browser.**

NetWatch is a local dashboard that shows **which processes use the network, which addresses and ports they talk to, and which sockets are open**. It brings transfer rates, recent history and a searchable table into a single interface.

It is built for people who need to **understand the network activity of a Linux machine** without relying on hosted monitoring services. The interface itself is currently in Portuguese.

![NetWatch dashboard preview with fictitious data](docs/assets/netwatch-demo.png)

> **Demo image:** the processes, IP addresses and numbers in the screenshot are fictitious. The GitHub Pages version also starts in this mode; opening the page collects no real information from your machine.

## Features

- **Network overview:** receive (RX) and transmit (TX) rates, available interfaces and a 60-second activity history.
- **Sockets and processes:** list TCP, UDP, raw and Unix sockets, with PID, state, local address and remote destination when available.
- **Search and filters:** by process, PID, IP or port, and by protocol, state, direction and the categories present on the machine.
- **Details:** socket inspector with reverse DNS and geolocation, when available and enabled.
- **Export:** save results as CSV or JSON, sort the table and freeze the view.
- **Local process management:** send SIGTERM/SIGKILL with authorization and PID identity checks, **only in the local interface**.

### What NetWatch does not do

NetWatch **does not capture or read packet contents**. It is not a firewall or an IDS/IPS. It inventories sockets and metadata exposed by the system; some connection directions are **inferences**. Visibility depends on user permissions, Linux namespaces and the available tools.

## Ways to use it

| Mode | What you see | Collector needed? |
| --- | --- | --- |
| **GitHub Pages preview** | Interactive dashboard with **fictitious data** | No |
| **Local NetWatch** | Real sockets and metrics, with protected local management | Yes |
| **Connected GitHub Pages** | Real data from your own machine, **read-only** | Yes |

GitHub Pages hosts only the HTML/CSS/JavaScript interface. **GitHub does not run Python, does not read the visitor's network and does not receive machine data.**

### 1. Run locally

**Requirements:** Linux with `/proc`, Python 3, `ss` (iproute2), `lsof` and a modern browser. Developed and validated with Python **3.14.9**. Node.js is only needed for tests and development.

```bash
git clone https://github.com/TheAnonx/netwatch.git
cd netwatch
bash ./start.sh
```

Open **http://127.0.0.1:9876** on the same computer. The collector listens only on `127.0.0.1`.

```bash
python3 -B scripts/service_ctl.py status
bash ./stop.sh
```

### 2. Try the preview

**[theanonx.github.io/netwatch](https://theanonx.github.io/netwatch/)** — all data is simulated and labeled as such.

### 3. Connect the page to your own machine

Start the collector allowing **the exact HTTPS origin** of the page:

```bash
bash ./stop.sh
NETWATCH_PAGES_ORIGIN=https://theanonx.github.io bash ./start.sh
cat .netwatch-pages-token
```

On the site, click **Fonte → Conectar meu computador** (Source → Connect my computer), paste the local code and accept the browser's local network permission if asked.

- The connection uses the loopback address **on the visitor's machine**, with token authentication and an authorized origin.
- Pairing is **read-only**: the site cannot use the process termination API.
- Command lines, executable paths, users and hostnames are omitted from responses to the public site. **IPs, PIDs and process names are still sensitive data.**
- The pairing code is renewed when the collector restarts. **Never publish it in issues, screenshots or commits.**

## Privacy and security

NetWatch is **local by default**. The API is restricted to loopback and the GitHub Pages integration must be explicitly enabled. External GeoIP is optional and off by default; when enabled, public IPs may be looked up at `ipwho.is`.

The collector does not need root. Terminating processes from the local interface requires origin verification, a CSRF token and process identity. **Do not expose port 9876 to the internet.**

See **[SECURITY.md](SECURITY.md)** for the threat model and limitations.

## How it works

The Python collector reads `ss`, `/proc`, `/proc/net/dev` and `lsof`, and serves the data on `127.0.0.1:9876`. The interface uses plain HTML, CSS and JavaScript, with optical effects based on the MIT project [liquid-glass-web](https://github.com/Meapri/liquid-glass-web), included in `web/vendor/liquid-glass/` with its license.

## Documentation (in Portuguese)

- [Installation and pairing](docs/INSTALLATION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Release process](docs/RELEASE.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Security](SECURITY.md)
- [Contributing](CONTRIBUTING.md)

## Tests

```bash
python3 -B -m unittest discover -s tests -v
node --check web/app.js
node --check web/pages.js
node --check web/demo.js
python3 -B scripts/build_pages.py
python3 -B scripts/check_release.py
```

## License

**[MIT](LICENSE)**. Third-party components keep their licenses in the `vendor` directories.
