# Nagios Core Monitoring Server — Complete Step-by-Step Lab Guide (CentOS Stream 10)

A reproducible, beginner-friendly Linux system administration lab guide for installing **Nagios Core 4.5.9** and **Nagios Plugins 2.4.12** on **CentOS Stream 10** (`Alpha`, `192.168.93.131`) and monitoring a remote Linux host (`Client`, `192.168.93.130`) over the LAN—while keeping **SELinux `Enforcing`** and **`firewalld` active**.

Every command in this guide is broken down individually with a plain-English explanation **before** the copy-paste block so you know exactly what each command does before running it on your server.

---

## Table of Contents

1. [Core Concepts (In Simple Words)](#1-core-concepts-in-simple-words)
2. [Lab Topology & Prerequisites](#2-lab-topology--prerequisites)
3. [Step 1: System Pre-Flight & Install Build Dependencies (`Alpha`)](#step-1-system-pre-flight--install-build-dependencies-alpha)
4. [Step 2: Create the `nagios` User & `nagcmd` Group, Download Nagios Core, & Configure](#step-2-create-the-nagios-user--nagcmd-group-download-nagios-core--configure)
5. [Step 3: Compile & Install Nagios Core, Service Unit, Configs, & Apache Web Config](#step-3-compile--install-nagios-core-service-unit-configs--apache-web-config)
6. [Step 4: Download, Compile, & Install Nagios Plugins (`2.4.12`)](#step-4-download-compile--install-nagios-plugins-2412)
7. [Step 5: Set Web Password, Configure SELinux & `firewalld`, & Start Services](#step-5-set-web-password-configure-selinux--firewalld--start-services)
8. [Step 6: Verify the Nagios Web Dashboard (`localhost`)](#step-6-verify-the-nagios-web-dashboard-localhost)
9. [Step 7: Configure Remote Host Monitoring (`Client` — `192.168.93.130`)](#step-7-configure-remote-host-monitoring-client--19216893130)
10. [Step 8: Verify `Client` (`PING` & `SSH`) on the Nagios Dashboard](#step-8-verify-client-ping--ssh-on-the-nagios-dashboard)
11. [Common Issues & Quick Fixes](#common-issues--quick-fixes)
12. [Optional Lab Cleanup / Reset Procedure](#optional-lab-cleanup--reset-procedure)

---

## 1. Core Concepts (In Simple Words)

Before typing any commands, understand how the three main parts of Nagios work together:

* **What is Nagios?**
  Nagios is a **24/7 automated watchman** for your servers and network services. Instead of logging into dozens of Linux machines manually every morning to check if a server is online, if SSH is accepting logins, or if disk space is full, Nagios runs automated checks every few minutes and displays their status on a web dashboard (`OK`, `WARNING`, `CRITICAL`, `UNKNOWN`).
* **What is Nagios Core?**
  Nagios Core is the **scheduling engine and web dashboard** running on your main monitoring server (`Alpha`). It reads configuration files (which tell Nagios *what* servers and services to watch), runs checks on a schedule, stores status history, and serves the web interface (`http://192.168.93.131/nagios`) through Apache (`httpd`). By itself, Nagios Core has no built-in way to test servers—it delegates every check to plugins.
* **What are Nagios Plugins?**
  Plugins are small **standalone check programs** stored in `/usr/local/nagios/libexec/` (such as `check_ping`, `check_ssh`, `check_http`, `check_disk`, and `check_load`). Nagios Core executes a plugin, and the plugin returns a simple exit code (`0 = OK`, `1 = Warning`, `2 = Critical`, `3 = Unknown`) along with a one-line status message.

---

## 2. Lab Topology & Prerequisites

| Machine | Hostname | IP Address | OS & Kernel | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Monitoring Server** | `Alpha` | `192.168.93.131/24` | CentOS Stream 10 (`6.12.0-277.el10.x86_64`) | Runs Apache `httpd 2.4.63`, Nagios Core `4.5.9`, and Nagios Plugins `2.4.12` |
| **Monitored Host** | `Client` | `192.168.93.130/24` | CentOS Stream 10 | Remote Linux host monitored for ICMP `PING` and TCP `22` (`SSH`) |

**Prerequisites:**
* Two CentOS Stream 10 VMs (`Alpha` and `Client`) on the same LAN subnet (`192.168.93.0/24`) with internet access during package/tarball downloads.
* Root shell access (`sudo -i`) on `Alpha`. *(If your lab uses different IP addresses, replace `192.168.93.131` and `192.168.93.130` with your own VM IPs.)*

---

## Step 1: System Pre-Flight & Install Build Dependencies (`Alpha`)

We compile Nagios Core and Nagios Plugins from official source archives so they install cleanly into `/usr/local/nagios/` with exact ownership and permissions. First, we verify our server identity and install the C compiler, Apache web server, PHP, and development libraries.

### 1.1 Check the hostname and OS details
**What this command does:** Displays the VM's static hostname (`Alpha`), operating system (`CentOS Stream 10`), and Linux kernel version so you confirm you are logged into the monitoring server and not the client.

```bash
hostnamectl
```

### 1.2 Check the IP address and network interface
**What this command does:** Prints a short (`-br`) summary of all network interfaces and IPv4/IPv6 addresses so you confirm `Alpha` has `192.168.93.131/24` up and active.

```bash
ip -br a
```

### 1.3 Verify SELinux is in `Enforcing` mode
**What this command does:** Checks the current SELinux security mode. In production RHEL/CentOS environments, SELinux stays `Enforcing` rather than being disabled.

```bash
getenforce
```

### 1.4 Enable the CodeReady Builder (`crb`) repository
**What this command does:** Unlocks CentOS Stream 10's `crb` repository, which provides developer header packages (such as `gd-devel`) required to compile Nagios's web status graphics.

```bash
dnf config-manager --set-enabled crb
```

### 1.5 Install all required compiler, web server, and library packages
**What this command does:** Uses `dnf` (with `-y` to auto-confirm) to install the GCC C compiler (`gcc`, `make`, `autoconf`, `automake`), archive tools (`wget`, `unzip`, `tar`), Apache web server (`httpd`), PHP (`php`, `php-cli`), graphics libraries (`gd`, `gd-devel`), and SSL/SNMP libraries (`openssl-devel`, `net-snmp`, `net-snmp-utils`, `perl`).

```bash
dnf install -y gcc glibc glibc-common make gettext automake autoconf wget unzip tar \
  openssl-devel net-snmp net-snmp-utils httpd php php-cli gd gd-devel perl
```

### Verification Output

```text
[root@Alpha ~]# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens33            UP             192.168.93.131/24 fe80::20c:29ff:fed0:b934/64
[root@Alpha ~]# getenforce
Enforcing
...
Complete!
```

![Step 1 Pre-Flight and Build Dependencies](../screenshots/01-preflight-and-packages.png)

---

## Step 2: Create the `nagios` User & `nagcmd` Group, Download Nagios Core, & Configure

In production Linux, background services should never run as `root` unnecessarily. We create a dedicated `nagios` system user and a shared `nagcmd` group so Apache (`apache`) can safely send web dashboard commands to Nagios Core.

### 2.1 Create the `nagios` system user
**What this command does:** Creates a non-login system account (`-r`) named `nagios` with its login shell set to `/sbin/nologin` so nobody can SSH into the server as `nagios`.

```bash
useradd -r -s /sbin/nologin nagios
```

### 2.2 Create the `nagcmd` command group
**What this command does:** Creates a dedicated Linux group named `nagcmd` used for passing external commands from the web interface to the Nagios daemon.

```bash
groupadd nagcmd
```

### 2.3 Add both `nagios` and `apache` users to `nagcmd`
**What these commands do:** Appends (`-aG`) `nagcmd` as a secondary group for both the `nagios` user and the `apache` web server user without removing their primary groups.

```bash
usermod -aG nagcmd nagios
usermod -aG nagcmd apache
```

### 2.4 Verify user and group memberships
**What these commands do:** Prints the UID, primary GID, and supplementary groups for `nagios` and `apache` so you confirm both belong to `nagcmd`.

```bash
id nagios
id apache
```

### 2.5 Move into `/tmp` and download Nagios Core `4.5.9`
**What these commands do:** Changes to `/tmp` (standard temporary build directory) and downloads the official Nagios Core `4.5.9` source archive from GitHub.

```bash
cd /tmp
wget [https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.9/nagios-4.5.9.tar.gz](https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.9/nagios-4.5.9.tar.gz)
```

### 2.6 Extract the archive and enter the source directory
**What these commands do:** Unpacks (`x` = extract, `z` = decompress gzip, `f` = filename) the `.tar.gz` archive into `/tmp/nagios-4.5.9/` and moves into that folder.

```bash
tar xzf nagios-4.5.9.tar.gz
cd nagios-4.5.9/
```

### 2.7 Run `./configure` to prepare the build
**What this command does:** Inspects your C compiler, headers, and systemd/Apache paths, and generates the build `Makefile` configured to use `nagcmd` for external command permissions.

```bash
./configure --with-command-group=nagcmd
```

### Verification Output

```text
[root@Alpha ~]# id nagios
uid=980(nagios) gid=980(nagios) groups=980(nagios),1001(nagcmd)
[root@Alpha ~]# id apache
uid=48(apache) gid=48(apache) groups=48(apache),1001(nagcmd)
...
*** Configuration summary for nagios 4.5.9 2024-12-19 ***:
        Nagios executable:  nagios
        Nagios user/group:  nagios,nagios
       Command user/group:  nagios,nagcmd
        Install ${prefix}:  /usr/local/nagios
           Init directory:  /lib/systemd/system
  Apache conf.d directory:  /etc/httpd/conf.d
```

![Step 2 Create Nagios User and Configure Build](../screenshots/02-nagios-user-download-configure.png)

---

## Step 3: Compile & Install Nagios Core, Service Unit, Configs, & Apache Web Config

Now we compile the Nagios Core C source code into runnable binaries and install each component into its system path.

### 3.1 Compile the Nagios Core engine and web CGIs
**What this command does:** Compiles the main `nagios` daemon, `nagiostats`, worker processes, and web CGI programs. The `-j$(nproc)` flag runs parallel compile jobs across all available CPU cores to finish faster.

```bash
make -j$(nproc) all
```

### 3.2 Install the Nagios binaries, CGIs, and web UI files
**What this command does:** Copies the compiled `nagios` binaries into `/usr/local/nagios/bin/`, CGI scripts into `sbin/`, and PHP/HTML/CSS dashboard files into `share/`.

```bash
make install
```

### 3.3 Install the `systemd` service unit
**What this command does:** Copies `nagios.service` into `/lib/systemd/system/nagios.service` so you can control Nagios using standard `systemctl` commands.

```bash
make install-init
```

### 3.4 Configure permissions on the external command directory
**What this command does:** Creates `/usr/local/nagios/var/rw` owned by `nagios:nagcmd` with the setgid bit (`2775`) so Apache can safely write web UI commands to the `nagios.cmd` pipe.

```bash
make install-commandmode
```

### 3.5 Install sample configuration files
**What this command does:** Populates `/usr/local/nagios/etc/` with default configuration files (`nagios.cfg`, `cgi.cfg`, `resource.cfg`, and `objects/*.cfg`).

```bash
make install-config
```

### 3.6 Install the Apache web configuration file
**What this command does:** Installs `/etc/httpd/conf.d/nagios.conf` so Apache maps `http://<server-ip>/nagios` to `/usr/local/nagios/share` and enables password authentication.

```bash
make install-webconf
```

### 3.7 Verify the installed directory structure
**What this command does:** Lists `/usr/local/nagios/` and `/etc/httpd/conf.d/nagios.conf` to confirm every directory (`bin`, `etc`, `libexec`, `sbin`, `share`, `var`) and the Apache config file were created properly.

```bash
ls -la /usr/local/nagios/ /etc/httpd/conf.d/nagios.conf
```

### Verification Output

```text
[root@Alpha nagios-4.5.9]# ls -la /usr/local/nagios/ /etc/httpd/conf.d/nagios.conf
-rw-r--r--. 1 root root 1679 Dec 14 20:17 /etc/httpd/conf.d/nagios.conf

/usr/local/nagios/:
total 8
drwxr-xr-x.  8 root   root     79 Dec 14 20:16 .
drwxr-xr-x. 13 root   root    145 Dec 14 20:16 ..
drwxrwxr-x.  2 nagios nagios   38 Dec 14 20:16 bin
drwxrwxr-x.  3 nagios nagios   74 Dec 14 20:16 etc
drwxrwxr-x.  2 nagios nagios    6 Dec 14 20:16 libexec
drwxrwxr-x.  2 nagios nagios 4096 Dec 14 20:16 sbin
drwxrwxr-x. 11 nagios nagios 4096 Dec 14 20:16 share
drwxrwxr-x.  5 nagios nagios   45 Dec 14 20:16 var
```

![Step 3 Compile and Install Nagios Core](../screenshots/03-nagios-core-make-install.png)

---

## Step 4: Download, Compile, & Install Nagios Plugins (`2.4.12`)

Notice `/usr/local/nagios/libexec` was empty after Step 3. Compiling **Nagios Plugins 2.4.12** installs ~50 official check binaries (`check_ping`, `check_ssh`, `check_http`, `check_disk`, `check_load`, etc.) into `/usr/local/nagios/libexec/`.

### 4.1 Download and extract Nagios Plugins `2.4.12`
**What these commands do:** Returns to `/tmp`, downloads the official Nagios Plugins `2.4.12` source archive, unpacks it, and enters `/tmp/nagios-plugins-2.4.12/`.

```bash
cd /tmp
wget [https://github.com/nagios-plugins/nagios-plugins/releases/download/release-2.4.12/nagios-plugins-2.4.12.tar.gz](https://github.com/nagios-plugins/nagios-plugins/releases/download/release-2.4.12/nagios-plugins-2.4.12.tar.gz)
tar xzf nagios-plugins-2.4.12.tar.gz
cd nagios-plugins-2.4.12/
```

### 4.2 Configure the plugins build
**What this command does:** Configures the plugins to install into `/usr/local/nagios/libexec/` with `nagios:nagios` ownership and links against OpenSSL (`--with-openssl`) so HTTPS certificate checks work.

```bash
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
```

### 4.3 Compile and install the plugins
**What these commands do:** Compiles all check binaries across all CPU cores (`make -j$(nproc)`) and installs them into `/usr/local/nagios/libexec/` (`make install`).

```bash
make -j$(nproc)
make install
```

### 4.4 List installed plugins and run a live `check_ping` test
**What these commands do:** Lists the first 20 plugin executables in `/usr/local/nagios/libexec/` and runs `check_ping` against `127.0.0.1` (`-w 100.0,20%` sets Warning at 100 ms RTT or 20% packet loss; `-c 500.0,60%` sets Critical at 500 ms RTT or 60% packet loss).

```bash
ls /usr/local/nagios/libexec/ | head -n 20
/usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100.0,20% -c 500.0,60%
```

### Verification Output

```text
[root@Alpha nagios-plugins-2.4.12]# /usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100.0,20% -c 500.0,60%
PING OK - Packet loss = 0%, RTA = 0.20 ms|rta=0.204000ms;100.000000;500.000000;0.000000 pl=0%;20;60;0
```

![Step 4 Compile and Install Nagios Plugins](../screenshots/04-nagios-plugins-install.png)

---

## Step 5: Set Web Password, Configure SELinux & `firewalld`, & Start Services

Before starting Apache and Nagios, we create the web login user (`nagiosadmin`), assign proper SELinux file contexts so SELinux `Enforcing` does not block the web UI, open HTTP port `80/tcp` in `firewalld`, and run a configuration syntax check.

### 5.1 Create the `nagiosadmin` web login user
**What this command does:** Creates (`-c`) `/usr/local/nagios/etc/htpasswd.users` and prompts you to enter and confirm a password for `nagiosadmin`. You will use this username and password to log into the Nagios web dashboard.

```bash
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```

### 5.2 Lock down permissions on `htpasswd.users`
**What these commands do:** Sets ownership to `nagios:nagcmd` and mode `640` so only `nagios` and `apache` (through `nagcmd`) can read the password file while other local users cannot.

```bash
chown nagios:nagcmd /usr/local/nagios/etc/htpasswd.users
chmod 640 /usr/local/nagios/etc/htpasswd.users
```

### 5.3 Set persistent SELinux contexts for Nagios web files, CGIs, and command pipe
**What these commands do:** Because `/usr/local/nagios/` was compiled manually, its files default to `usr_t`, which SELinux blocks Apache from reading or executing. These `semanage fcontext` rules tell SELinux to treat `share/` as web content (`httpd_sys_content_t`), `sbin/` as executable CGI scripts (`httpd_sys_script_exec_t`), and `var/rw/` as writable web data (`httpd_sys_rw_content_t`), and `restorecon -Rv` applies those labels immediately.

```bash
semanage fcontext -a -t httpd_sys_content_t "/usr/local/nagios/share(/.*)?"
semanage fcontext -a -t httpd_sys_script_exec_t "/usr/local/nagios/sbin(/.*)?"
semanage fcontext -a -t httpd_sys_rw_content_t "/usr/local/nagios/var/rw(/.*)?"
restorecon -Rv /usr/local/nagios/
```

### 5.4 Allow HTTP (`80/tcp`) through `firewalld`
**What these commands do:** Adds the `http` service permanently (`--permanent`) to the active firewall zone, reloads `firewalld` so the rule takes effect immediately, and lists active allowed services to confirm `http` is enabled.

```bash
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
firewall-cmd --list-services
```

### 5.5 Validate Nagios configuration before starting
**What this command does:** Runs Nagios's built-in pre-flight verification (`-v`) against `/usr/local/nagios/etc/nagios.cfg` to ensure there are zero syntax errors or circular dependencies.

```bash
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

### 5.6 Start and enable `httpd` and `nagios`
**What this command does:** Starts both Apache (`httpd`) and `nagios` immediately (`--now`) and creates boot symlinks (`enable`) so both start automatically after a reboot.

```bash
systemctl enable --now httpd nagios
```

### Verification Output

```text
[root@Alpha nagios-plugins-2.4.12]# firewall-cmd --list-services
cockpit dhcpv6-client http ssh
[root@Alpha nagios-plugins-2.4.12]# /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
...
Total Warnings: 0
Total Errors:   0

Things look okay - No serious problems were detected during the pre-flight check
```

![Step 5 Web Auth, SELinux, firewalld, and Service Startup](../screenshots/05-web-auth-selinux-firewalld.png)

---

## Step 6: Verify the Nagios Web Dashboard (`localhost`)

Before adding your remote host, confirm that Apache authentication works and Nagios Core is actively monitoring its default local host (`localhost`, `127.0.0.1`).

### Procedure
1. Open a web browser and navigate to:
   ```text
   [http://192.168.93.131/nagios/](http://192.168.93.131/nagios/)
   ```
2. Log in with:
   * **Username:** `nagiosadmin`
   * **Password:** *(the password you created in Step 5.1)*
3. In the left sidebar under **Current Status**, click **Hosts** -> **localhost**. Confirm **Host Status** is green **`UP`** (`PING OK - Packet loss = 0%, RTA = 0.21 ms`) and **Host Commands** are enabled on the right panel.

![Step 6 Nagios Web UI Localhost Status](../screenshots/06-nagios-web-ui-localhost.png)

---

## Step 7: Configure Remote Host Monitoring (`Client` — `192.168.93.130`)

Now we configure `Alpha` to monitor our second CentOS Stream 10 VM (`Client` at `192.168.93.130`). Make sure `Client` is powered on before starting this step.

### 7.1 Test ICMP ping and the `check_ssh` plugin from `Alpha` to `Client`
**What these commands do:** Sends 2 ping packets (`-c 2`) to `192.168.93.130` to confirm network connectivity, then runs `/usr/local/nagios/libexec/check_ssh` against `192.168.93.130` to verify `Client`'s SSH service responds on TCP port `22`.

```bash
ping -c 2 192.168.93.130
/usr/local/nagios/libexec/check_ssh 192.168.93.130
```

### 7.2 Create `/usr/local/nagios/etc/objects/hosts.cfg` for `Client`
**What this command does:** Writes a clean object configuration file defining:
* A **`host`** object named `Client` (`192.168.93.130`) using the `linux-server` template.
* A **`PING`** service check (`check_ping!100.0,20%!500.0,60%`) to monitor network reachability and latency every 5 minutes (`check_interval 5`).
* An **`SSH`** service check (`check_ssh`) to monitor whether `sshd` is accepting logins every 5 minutes.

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
```

### 7.3 Set ownership and permissions on `hosts.cfg`
**What these commands do:** Sets `nagios:nagios` ownership and `664` file permissions to match the rest of the files inside `/usr/local/nagios/etc/objects/`.

```bash
chown nagios:nagios /usr/local/nagios/etc/objects/hosts.cfg
chmod 664 /usr/local/nagios/etc/objects/hosts.cfg
```

### 7.4 Register `hosts.cfg` inside `/usr/local/nagios/etc/nagios.cfg`
**What this command does:** Checks whether `objects/hosts.cfg` is already listed in `nagios.cfg` (`grep -q`), and if not, inserts `cfg_file=/usr/local/nagios/etc/objects/hosts.cfg` directly below `localhost.cfg` so Nagios loads our remote host definition.

```bash
grep -q "objects/hosts.cfg" /usr/local/nagios/etc/nagios.cfg || \
  sed -i '/localhost.cfg/a cfg_file=/usr/local/nagios/etc/objects/hosts.cfg' /usr/local/nagios/etc/nagios.cfg
```

### 7.5 Validate the updated configuration and restart `nagios`
**What these commands do:** Runs `nagios -v` to confirm Nagios now recognizes **2 hosts** and **10 services** with `0` warnings and `0` errors, restarts the `nagios` daemon to apply the change, and checks `systemctl status nagios`.

```bash
/usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
systemctl restart nagios
systemctl status nagios --no-pager
```

### Verification Output

```text
[root@Alpha nagios-plugins-2.4.12]# /usr/local/nagios/libexec/check_ssh 192.168.93.130
SSH OK - OpenSSH_9.9 (protocol 2.0) | time=0.107322s;;;0.000000;10.000000
...
Checking objects...
        Checked 10 services.
        Checked 2 hosts.
...
Total Warnings: 0
Total Errors:   0
```

![Step 7 Client Host Configuration and Pre-Flight Verification](../screenshots/07-client-host-config-verify.png)

---

## Step 8: Verify `Client` (`PING` & `SSH`) on the Nagios Dashboard

Confirm in the browser that `Alpha` has scheduled and executed both active service checks against `Client` (`192.168.93.130`).

### Procedure
1. Refresh `http://192.168.93.131/nagios/`.
2. In the left sidebar under **Current Status**, click **Hosts** (or **Services**) and open **Service Status Details For Host 'Client'**.
   *(Tip: If a service initially shows `PENDING` before its first scheduled check runs, click the service name -> **Re-schedule the next check of this service** -> **Commit**, then refresh after ~10 seconds.)*
3. Confirm both checks show green **`OK`** statuses:
   * **`PING`:** `OK` (`PING OK - Packet loss = 0%, RTA = 2.25 ms`)
   * **`SSH`:** `OK` (`SSH OK - OpenSSH_9.9 (protocol 2.0)`)

![Step 8 Nagios Dashboard Monitoring Client Host](../screenshots/08-nagios-dashboard-client-monitored.png)

---

## Common Issues & Quick Fixes

| Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| Browser cannot reach `http://192.168.93.131/nagios/` | `firewalld` is blocking port `80/tcp` or `httpd` is stopped | Run `systemctl enable --now httpd` and `firewall-cmd --add-service=http --permanent && firewall-cmd --reload` on `Alpha` |
| `403 Forbidden` or CGI execution error in web UI | SELinux labels under `/usr/local/nagios/` are still `usr_t` | Run the `semanage fcontext` commands in Step 5.3 and `restorecon -Rv /usr/local/nagios/` |
| `Error: Could not open command file '/usr/local/nagios/var/rw/nagios.cmd'` when clicking web UI commands | `apache` is not in `nagcmd` or `var/rw` lacks `httpd_sys_rw_content_t` | Run `usermod -aG nagcmd apache`, `restorecon -Rv /usr/local/nagios/var/rw`, and `systemctl restart httpd nagios` |
| `nagios -v` reports a duplicate host or syntax error | Duplicate `define host` block or typo in `hosts.cfg` | Open `/usr/local/nagios/etc/objects/hosts.cfg` at the line number shown by `nagios -v`, fix the syntax, and re-run `nagios -v` before restarting |
| `Client` shows `DOWN` or `SSH CRITICAL - Connection refused` | `Client` VM is powered off, IP changed, or `sshd` is stopped | Check `ip -br a` and `systemctl status sshd` on `Client` (`192.168.93.130`) |

---

## Optional Lab Cleanup / Reset Procedure

To remove Nagios Core, Nagios Plugins, and temporary build files from `Alpha` (`192.168.93.131`) and return the VM to its clean baseline state:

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