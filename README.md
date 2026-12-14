<div align="center">

# Nagios-linux-server

### Source-Compiled Nagios Core 4.5.9 Monitoring Server on CentOS Stream 10

Deploys **Nagios Core 4.5.9** and **Nagios Plugins 2.4.12** from source on **CentOS Stream 10** with **Apache `httpd` 2.4.63**, **SELinux `Enforcing`**, and **`firewalld`** active to monitor a remote Linux host over ICMP `PING` and TCP `22` (`SSH`).

[![Status](https://img.shields.io/badge/Status-Verified_Lab-1a7f37?style=flat-square&labelColor=334155)](docs/nagios-monitoring-lab-guide.md)
[![Version](https://img.shields.io/badge/Version-v1.0.0-8250df?style=flat-square&labelColor=334155)](docs/nagios-monitoring-lab-guide.md)
[![License](https://img.shields.io/badge/License-MIT-9a6700?style=flat-square&labelColor=334155)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-Screenshots-0969da?style=flat-square&labelColor=334155)](#screenshots--demonstration)
[![OS](https://img.shields.io/badge/OS-CentOS_Stream_10-0969da?style=flat-square&logo=centos&logoColor=white&labelColor=334155)](#tech-stack)
[![SELinux](https://img.shields.io/badge/SELinux-Enforcing-1a7f37?style=flat-square&logo=linux&logoColor=white&labelColor=334155)](#security--operational-considerations)

**Install. Configure. Secure. Verify.**

[Overview](#overview) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Implementation](#implementation) • [Screenshots](#screenshots--demonstration) • [Troubleshooting](#troubleshooting) • [Roadmap](#roadmap)

<br />

<img src="screenshots/08-nagios-dashboard-client-monitored.png" alt="Nagios Core 4.5.9 dashboard showing Client host with PING OK and SSH OK" width="85%" />

<sub>Nagios Core 4.5.9 web interface on Alpha monitoring Client (192.168.93.130) with PING OK (2.25 ms) and SSH OK (OpenSSH 9.9).</sub>

<br />

<table>
  <tr>
    <td align="center"><h3>2</h3><sub>HOSTS MONITORED</sub></td>
    <td align="center"><h3>10</h3><sub>ACTIVE SERVICES</sub></td>
    <td align="center"><h3>2.25 ms</h3><sub>CLIENT PING RTA</sub></td>
    <td align="center"><h3>0</h3><sub>CONFIG ERRORS</sub></td>
    <td align="center"><h3>Enforcing</h3><sub>SELINUX MODE</sub></td>
  </tr>
</table>

</div>

---

## Overview

Manual server checks do not scale across multi-host Linux environments: an unresponsive node or stopped `sshd` daemon often goes unnoticed until a user reports an outage. This lab builds a centralized **Nagios Core 4.5.9** monitoring server with **Nagios Plugins 2.4.12** and **Apache `httpd` 2.4.63** on **CentOS Stream 10** (`Alpha`, `192.168.93.131/24`, Kernel `6.12.0-277.el10.x86_64`), and verifies active `PING` and `SSH` monitoring against a second CentOS Stream 10 VM (`Client`, `192.168.93.130/24`) on VMware Workstation.

> [!NOTE]
> This lab runs locally on VMware Workstation at zero cloud cost. Replace `192.168.93.131` and `192.168.93.130` with your own host IPs if your lab subnet differs from `192.168.93.0/24`.

### Lab Topology

| Node | Role | Address | Details |
| :--- | :--- | :--- | :--- |
| `Alpha` | Monitoring server | `192.168.93.131/24` | Interface `ens33`, Kernel `6.12.0-277.el10.x86_64`, Nagios Core `4.5.9`, Apache `httpd 2.4.63` on `80/tcp` |
| `Client` | Monitored Linux host | `192.168.93.130/24` | CentOS Stream 10 target checked via ICMP `PING` and TCP `22` (`OpenSSH_9.9`) |

### What I Built

* **Source-Compiled Nagios Core `4.5.9` & Plugins `2.4.12`:** Enabled the CentOS Stream 10 `crb` repository, compiled Nagios Core with `--with-command-group=nagcmd` under `/usr/local/nagios/`, installed the `nagios.service` systemd unit, and compiled Nagios Plugins with OpenSSL `3.5.9` support into `/usr/local/nagios/libexec/`.
* **SELinux Enforcing & Active `firewalld`:** Instead of disabling SELinux or stopping `firewalld`, I mapped persistent SELinux contexts (`httpd_sys_content_t` on `share/`, `httpd_sys_script_exec_t` on `sbin/`, and `httpd_sys_rw_content_t` on `var/rw/`), ran `restorecon -Rv /usr/local/nagios/`, and persistently opened `http` (`80/tcp`) in `firewalld`.
* **Least-Privilege Service & Web Command Isolation:** Created a non-login `nagios` system user (`uid=980`), placed both `nagios` and `apache` (`uid=48`) into `nagcmd` (`gid=1001`), and locked `/usr/local/nagios/etc/htpasswd.users` to `nagios:nagcmd` (`640`).
* **Validated Remote Host Monitoring (`Client`):** Created `/usr/local/nagios/etc/objects/hosts.cfg` for `Client` (`192.168.93.130`) with `PING` and `SSH` checks, verified zero warnings and zero errors with `nagios -v`, and confirmed green `OK` states in the web dashboard.

---

## Tech Stack

<div align="center">

<a href="https://skillicons.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=linux%2Credhat%2Cbash%2Cvim%2Cgit%2Cgithub&theme=dark" /><source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=linux%2Credhat%2Cbash%2Cvim%2Cgit%2Cgithub&theme=light" /><img src="https://skillicons.dev/icons?i=linux%2Credhat%2Cbash%2Cvim%2Cgit%2Cgithub&theme=light" alt="Linux, Red Hat, Bash, Vim, Git, GitHub" height="48" /></picture></a> <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icons/nagios-icon-dark.svg" /><source media="(prefers-color-scheme: light)" srcset="assets/icons/nagios-icon-light.svg" /><img src="assets/icons/nagios-icon-light.svg" alt="Nagios Core Monitoring" height="48" /></picture>

</div>

| Component | Version or Package | Architectural Role |
| :--- | :--- | :--- |
| **CentOS Stream 10** | Kernel `6.12.0-277.el10.x86_64` | RHEL-family Linux OS hosting both `Alpha` (`192.168.93.131`) and `Client` (`192.168.93.130`) |
| **Nagios Core** | `4.5.9` (source build) | Scheduling engine, object configuration processor, and CGI web dashboard under `/usr/local/nagios/` |
| **Nagios Plugins** | `2.4.12` (source build) | Standalone check binaries (`check_ping`, `check_ssh`, `check_http`, `check_disk`) in `/usr/local/nagios/libexec/` |
| **Apache HTTP Server** | `httpd-2.4.63-18.el10` | Serves `/nagios/` and `/nagios/cgi-bin/` over `80/tcp` with HTTP Basic authentication |
| **PHP & GD Libraries** | `php-8.3.37`, `gd-2.3.3` | Renders Nagios Core web interface pages, status maps, and trend charts |
| **Toolchain & OpenSSL** | `gcc-14.4.1`, `make-4.4.1`, `openssl-3.5.9` | Compiles Nagios Core and Plugins from source with TLS/SSL check support |
| **SELinux & `firewalld`** | `Enforcing` + `http` (`80/tcp`) | Confines Apache access to Nagios directories and restricts exposed host firewall services |
| **systemd & Diagnostics** | `systemctl`, `nagios -v`, `ping` | Manages `httpd.service` and `nagios.service` lifecycle and validates config files before restarts |

---

## Architecture

### 1. Nagios Core Monitoring Architecture

An administrator authenticates to Apache `httpd 2.4.63` on `Alpha` (`192.168.93.131`) over HTTP (`80/tcp`). Nagios Core `4.5.9` reads `/usr/local/nagios/etc/objects/hosts.cfg` and runs `check_ping` and `check_ssh` against `Client` (`192.168.93.130`) over the LAN while SELinux remains `Enforcing` and `firewalld` stays active.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/nagios-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/nagios-architecture-light.svg" />
    <img src="assets/diagrams/nagios-architecture-light.svg" alt="Nagios Core 4.5.9 monitoring architecture on CentOS Stream 10 with Alpha monitoring Client over PING and SSH" width="100%" />
  </picture>
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    BROWSER["Admin Browser<br/>HTTP Basic · nagiosadmin"]
    subgraph ALPHA["Alpha · 192.168.93.131 · CentOS Stream 10"]
        HTTPD["Apache httpd 2.4.63<br/>TCP :80 · PHP 8.3.37"]
        NAGIOS["Nagios Core 4.5.9<br/>Plugins 2.4.12 · SELinux Enforcing"]
        HTTPD -->|"CGI · nagcmd"| NAGIOS
    end
    CLIENT["Client VM · 192.168.93.130<br/>PING OK 2.25 ms · OpenSSH 9.9"]
    BROWSER -->|"HTTP 80/tcp"| HTTPD
    NAGIOS -->|"ICMP PING + TCP 22 SSH"| CLIENT

    classDef client fill:#dbeafe,stroke:#0969da,color:#1f2328
    classDef control fill:#ede9fe,stroke:#8250df,color:#1f2328
    classDef target fill:#dcfce7,stroke:#1a7f37,color:#1f2328
    class BROWSER client
    class HTTPD,NAGIOS control
    class CLIENT target
    style ALPHA fill:transparent
```

</details>

### 2. Active Check Execution & Web Command Flow

Track 1 shows the 5-minute active check loop where Nagios Core spawns worker processes to run `check_ping` and `check_ssh` against `Client` and records exit code `0` (`OK`). Track 2 shows how authenticated web actions pass from `cmd.cgi` (`apache` in `nagcmd`) through the SELinux-labeled `/usr/local/nagios/var/rw/nagios.cmd` pipe to the Nagios daemon.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/nagios-check-lifecycle-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/nagios-check-lifecycle-light.svg" />
    <img src="assets/diagrams/nagios-check-lifecycle-light.svg" alt="Active Nagios check execution pipeline and authenticated external web command flow through nagcmd" width="100%" />
  </picture>
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    S1["1. Nagios Scheduler<br/>check_interval 5m"] --> S2["2. Plugin Execution<br/>check_ping · check_ssh"]
    S2 -->|"LAN"| S3["3. Client Probe<br/>192.168.93.130"]
    S3 -->|"Exit 0 OK"| S4["4. Dashboard Updated<br/>PING 2.25 ms · SSH OK"]

    W1["1. Admin Browser<br/>Re-schedule check"] -->|"HTTP"| W2["2. Apache cmd.cgi<br/>apache in nagcmd"]
    W2 -->|"write"| W3["3. Command Pipe<br/>var/rw/nagios.cmd"]
    W3 -->|"FIFO"| W4["4. Nagios Worker<br/>Immediate check"]

    classDef step fill:#ede9fe,stroke:#8250df,color:#1f2328
    classDef net fill:#dbeafe,stroke:#0969da,color:#1f2328
    classDef ok fill:#dcfce7,stroke:#1a7f37,color:#1f2328
    class S1,S2,W2,W3 step
    class S3,W1 net
    class S4,W4 ok
```

</details>

---

## Repository Structure

```text
Nagios-linux-server/
├── README.md                                     # Portfolio overview, architecture, walkthrough, and verification proof
├── LICENSE                                       # Repository license
├── .gitignore
├── assets/
│   ├── diagrams/
│   │   ├── nagios-architecture-dark.svg          # Animated Nagios Core architecture diagram (dark theme)
│   │   ├── nagios-architecture-light.svg         # Animated Nagios Core architecture diagram (light theme)
│   │   ├── nagios-check-lifecycle-dark.svg       # Animated active check and web command flow (dark theme)
│   │   └── nagios-check-lifecycle-light.svg      # Animated active check and web command flow (light theme)
│   └── icons/
│       ├── nagios-icon-dark.svg                  # Custom Nagios Core Tech Stack icon (dark theme)
│       └── nagios-icon-light.svg                 # Custom Nagios Core Tech Stack icon (light theme)   
├── docs/
│   └── nagios-monitoring-lab-guide.md            # Complete 8-step reproducible lab guide with per-command explanations
└── screenshots/
    ├── 01-preflight-and-packages.png             # Hostname, IP, SELinux Enforcing, CRB, and build dependencies
    ├── 02-nagios-user-download-configure.png     # nagios user, nagcmd group, and ./configure summary
    ├── 03-nagios-core-make-install.png           # Nagios Core 4.5.9 compilation and /usr/local/nagios layout
    ├── 04-nagios-plugins-install.png             # Nagios Plugins 2.4.12 install and check_ping verification
    ├── 05-web-auth-selinux-firewalld.png         # htpasswd, SELinux restorecon, firewalld http, and nagios -v
    ├── 06-nagios-web-ui-localhost.png            # Nagios Core 4.5.9 web UI showing localhost UP
    ├── 07-client-host-config-verify.png          # check_ssh, hosts.cfg validation (2 hosts, 10 services), and restart
    └── 08-nagios-dashboard-client-monitored.png  # Web dashboard showing Client PING OK (2.25 ms) and SSH OK
```

---

## Implementation

For the full per-command walkthrough explaining every flag before you run it, see [`docs/nagios-monitoring-lab-guide.md`](docs/nagios-monitoring-lab-guide.md).

> [!IMPORTANT]
> Run all commands on `Alpha` (`192.168.93.131`) as `root` (for example via `sudo -i`). Ensure `Client` (`192.168.93.130`) is powered on and reachable on TCP port `22` before Step 5.

<details>
<summary><b>Environment Variables &amp; Configuration Parameters</b></summary>

> Never commit real passwords, `htpasswd.users` hashes, or production IPs/credentials to Git. Replace placeholder values to match your environment.

| Parameter | Lab Value | Purpose |
| :--- | :--- | :--- |
| `MONITORING_SERVER` | `Alpha` (`192.168.93.131/24`) | CentOS Stream 10 host running Nagios Core `4.5.9` and Apache `httpd 2.4.63` |
| `TARGET_HOST` | `Client` (`192.168.93.130/24`) | Remote CentOS Stream 10 VM monitored via `PING` and `SSH` |
| `NAGIOS_PREFIX` | `/usr/local/nagios` | Source installation root (`bin`, `etc`, `libexec`, `sbin`, `share`, `var`) |
| `NAGIOS_USER` | `nagios` (`uid=980`, `/sbin/nologin`) | Least-privilege service account running the Nagios daemon and plugins |
| `COMMAND_GROUP` | `nagcmd` (`gid=1001`) | Shared group allowing `apache` and `nagios` to communicate via `var/rw/nagios.cmd` |
| `WEB_ADMIN_USER` | `nagiosadmin` | HTTP Basic auth user stored in `/usr/local/nagios/etc/htpasswd.users` |
| `HOST_OBJECT_FILE` | `/usr/local/nagios/etc/objects/hosts.cfg` | Object definitions for `Client` (`host`, `PING`, and `SSH` services) |

</details>

### 1. Install Build Dependencies and Create Service Accounts (`Alpha`)

```bash
dnf config-manager --set-enabled crb
dnf install -y gcc glibc glibc-common make gettext automake autoconf wget unzip tar \
  openssl-devel net-snmp net-snmp-utils httpd php php-cli gd gd-devel perl

useradd -r -s /sbin/nologin nagios
groupadd nagcmd
usermod -aG nagcmd nagios
usermod -aG nagcmd apache
id nagios && id apache
```

### 2. Compile and Install Nagios Core `4.5.9`

```bash
cd /tmp
wget https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.9/nagios-4.5.9.tar.gz
tar xzf nagios-4.5.9.tar.gz
cd nagios-4.5.9/
./configure --with-command-group=nagcmd
make -j$(nproc) all
make install
make install-init
make install-commandmode
make install-config
make install-webconf
```

### 3. Compile and Install Nagios Plugins `2.4.12`

```bash
cd /tmp
wget https://github.com/nagios-plugins/nagios-plugins/releases/download/release-2.4.12/nagios-plugins-2.4.12.tar.gz
tar xzf nagios-plugins-2.4.12.tar.gz
cd nagios-plugins-2.4.12/
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
make -j$(nproc)
make install
/usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100.0,20% -c 500.0,60%
```

### 4. Configure Web Auth, SELinux Contexts, `firewalld`, and Start Services

```bash
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
chown nagios:nagcmd /usr/local/nagios/etc/htpasswd.users
chmod 640 /usr/local/nagios/etc/htpasswd.users

semanage fcontext -a -t httpd_sys_content_t "/usr/local/nagios/share(/.*)?"
semanage fcontext -a -t httpd_sys_script_exec_t "/usr/local/nagios/sbin(/.*)?"
semanage fcontext -a -t httpd_sys_rw_content_t "/usr/local/nagios/var/rw(/.*)?"
restorecon -Rv /usr/local/nagios/

firewall-cmd --add-service=http --permanent
firewall-cmd --reload

/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
systemctl enable --now httpd nagios
```

### 5. Register Remote Host `Client` (`192.168.93.130`) and Validate

```bash
cat << 'EOF' > /usr/local/nagios/etc/objects/hosts.cfg
define host {
    use                     linux-server
    host_name               Client
    alias                   CentOS Stream 10 Client VM
    address                 192.168.93.130
    max_check_attempts      5
    check_period            24x7
    notification_interval   30
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               Client
    service_description     PING
    check_command           check_ping!100.0,20%!500.0,60%
    max_check_attempts      5
    check_interval          5
    retry_interval          1
    check_period            24x7
    notification_interval   30
    notification_period     24x7
}

define service {
    use                     generic-service
    host_name               Client
    service_description     SSH
    check_command           check_ssh
    max_check_attempts      5
    check_interval          5
    retry_interval          1
    check_period            24x7
    notification_interval   30
    notification_period     24x7
}
EOF

chown nagios:nagios /usr/local/nagios/etc/objects/hosts.cfg
chmod 664 /usr/local/nagios/etc/objects/hosts.cfg
grep -q "objects/hosts.cfg" /usr/local/nagios/etc/nagios.cfg || \
  sed -i '/localhost.cfg/a cfg_file=/usr/local/nagios/etc/objects/hosts.cfg' /usr/local/nagios/etc/nagios.cfg

/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
systemctl restart nagios
```

### 6. Observed Verification Output

```text
[root@Alpha nagios-plugins-2.4.12]# /usr/local/nagios/libexec/check_ssh 192.168.93.130
SSH OK - OpenSSH_9.9 (protocol 2.0) | time=0.107322s;;;0.000000;10.000000

Checking objects...
        Checked 10 services.
        Checked 2 hosts.
Total Warnings: 0
Total Errors:   0
```

---

## Skills Demonstrated

* **Linux Monitoring & Source Compilation:** Compiled Nagios Core `4.5.9` and Nagios Plugins `2.4.12` from source with OpenSSL `3.5.9` support and configured systemd unit management (`nagios.service`, `httpd.service`).
* **SELinux & Host Firewall Hardening:** Maintained SELinux in `Enforcing` mode by defining persistent `semanage fcontext` rules (`httpd_sys_content_t`, `httpd_sys_script_exec_t`, `httpd_sys_rw_content_t`) and keeping `firewalld` active with only `http` (`80/tcp`) added.
* **Configuration Validation & Object Modeling:** Authored modular host and service definitions in `/usr/local/nagios/etc/objects/hosts.cfg` and enforced pre-flight checks (`nagios -v`) before daemon restarts.
* **Multi-Host Network Diagnostics:** Verified ICMP latency (`2.25 ms`, `0%` packet loss) and remote SSH banner handshakes (`OpenSSH_9.9`) across two CentOS Stream 10 VMs.

---

## Screenshots & Demonstration

| Stage | Verification Proof |
| :--- | :--- |
| **1. Pre-Flight & Build Dependencies** | ![Pre-Flight and Build Dependencies](screenshots/01-preflight-and-packages.png) |
| **2. Service Accounts & `./configure` Summary** | ![Nagios User and Configure Summary](screenshots/02-nagios-user-download-configure.png) |
| **3. Nagios Core `4.5.9` Compilation & Layout** | ![Nagios Core Make Install](screenshots/03-nagios-core-make-install.png) |
| **4. Nagios Plugins `2.4.12` & `check_ping` Test** | ![Nagios Plugins Install](screenshots/04-nagios-plugins-install.png) |
| **5. `htpasswd`, SELinux, `firewalld`, & `nagios -v`** | ![Web Auth SELinux and Firewalld](screenshots/05-web-auth-selinux-firewalld.png) |
| **6. Web Dashboard (`localhost` UP)** | ![Nagios Web UI Localhost](screenshots/06-nagios-web-ui-localhost.png) |
| **7. `Client` Host Config & Pre-Flight Check** | ![Client Host Config Verify](screenshots/07-client-host-config-verify.png) |
| **8. Dashboard Monitoring `Client` (`PING` & `SSH` OK)** | ![Nagios Dashboard Client Monitored](screenshots/08-nagios-dashboard-client-monitored.png) |

---

## Troubleshooting

Full troubleshooting notes are in [`docs/nagios-monitoring-lab-guide.md#common-issues--quick-fixes`](docs/nagios-monitoring-lab-guide.md#common-issues--quick-fixes).

| Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| Browser cannot reach `http://192.168.93.131/nagios/` | `firewalld` blocks `80/tcp` or `httpd` is stopped | Run `systemctl enable --now httpd` and `firewall-cmd --add-service=http --permanent && firewall-cmd --reload` on `Alpha` |
| `403 Forbidden` or CGI failure in the web UI | `/usr/local/nagios/` files retain default `usr_t` SELinux labels | Apply `semanage fcontext` rules for `share/`, `sbin/`, and `var/rw/`, then run `restorecon -Rv /usr/local/nagios/` |
| External web commands fail on `var/rw/nagios.cmd` | `apache` is missing from `nagcmd` or `var/rw` lacks `httpd_sys_rw_content_t` | Run `usermod -aG nagcmd apache`, `restorecon -Rv /usr/local/nagios/var/rw`, and `systemctl restart httpd nagios` |
| `nagios -v` fails after editing `hosts.cfg` | Duplicate `define host` block or syntax typo | Inspect `/usr/local/nagios/etc/objects/hosts.cfg` at the reported line and re-run `nagios -v` before restarting |

---

## Security & Operational Considerations

* **Least-Privilege Permissions:** `nagios` runs with `/sbin/nologin`, `/usr/local/nagios/etc/htpasswd.users` is restricted to `640` (`nagios:nagcmd`), and SELinux remains `Enforcing` throughout.
* **Known Limitations (tracked in the [Roadmap](#roadmap)):** The web UI runs over plain HTTP (`80/tcp`) without a source-subnet firewall restriction, and remote checks currently cover network-facing services (`PING`, `SSH`) rather than internal host metrics (CPU load, root disk usage) via NRPE.

> [!WARNING]
> Do not expose plain HTTP Basic authentication (`80/tcp`) outside an isolated lab VLAN. Enable HTTPS (`mod_ssl`) and restrict `firewalld` source IPs before production deployment.

### Cleanup / Rollback

To remove Nagios Core, Nagios Plugins, and temporary build directories from `Alpha` (`192.168.93.131`) and restore the baseline firewall state:

```bash
systemctl disable --now nagios httpd
rm -f /lib/systemd/system/nagios.service /etc/httpd/conf.d/nagios.conf
systemctl daemon-reload
rm -rf /usr/local/nagios /tmp/nagios-4.5.9* /tmp/nagios-plugins-2.4.12*
userdel nagios
groupdel nagcmd 2>/dev/null || true
firewall-cmd --remove-service=http --permanent
firewall-cmd --reload
```

---

## Key Learnings

* **Manual source installs require explicit SELinux labeling:** Compiling into `/usr/local/nagios/` leaves files labeled `usr_t`. Applying `httpd_sys_content_t`, `httpd_sys_script_exec_t`, and `httpd_sys_rw_content_t` via `semanage fcontext` and `restorecon` kept SELinux `Enforcing` while enabling full CGI and external command functionality.
* **Nagios 4 syntax replaces legacy Nagios 3 directives:** Using `check_interval` and `retry_interval` instead of the deprecated `normal_check_interval` kept `nagios -v` at `0` warnings.
* **Pre-flight validation prevents monitoring outages:** Running `/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg` caught object counts (`2` hosts, `10` services) and confirmed clean syntax before every daemon restart.

---

## Roadmap

- [x] Compile and install Nagios Core `4.5.9` and Nagios Plugins `2.4.12` on CentOS Stream 10 (`Alpha`)
- [x] Enforce SELinux (`Enforcing`), `nagcmd` least-privilege permissions, and persistent `firewalld` `http` rules
- [x] Verify `localhost` (`127.0.0.1`) monitoring via authenticated web dashboard (`nagiosadmin`)
- [x] Add remote host `Client` (`192.168.93.130`) with active `PING` and `SSH` checks
- [ ] Deploy NRPE on `Client` (`5666/tcp`) to monitor internal CPU load, RAM, and `/` disk utilization
- [ ] Enable HTTPS (`mod_ssl`) with an internal CA certificate for encrypted dashboard logins
- [ ] Restrict `80/tcp` and `443/tcp` in `firewalld` to `192.168.93.0/24` using rich rules

---

<div align="center">

<sub>Built and verified on VMware Workstation · CentOS Stream 10 · Released under the [MIT License](LICENSE)</sub>

</div>