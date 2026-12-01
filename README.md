# LIDAT — Linux Intrusion Detection & Alerting Toolkit

**Monitor. Detect. Alert. Secure Linux Systems.**

LIDAT (Linux Intrusion Detection & Alerting Toolkit) is a host-based intrusion detection project designed to monitor Linux authentication logs, identify suspicious login activities, and generate security alerts through a local web dashboard.

The project uses real authentication logs from an Ubuntu system and can be tested using controlled SSH login attempts from another Linux machine, such as Parrot OS.

## Key Features

- **SSH Brute-Force Detection:** Detects repeated failed SSH login attempts from the same source IP.
- **Sudo Failure Monitoring:** Identifies repeated failed sudo authentication attempts.
- **New User Detection:** Monitors system logs for newly created local accounts.
- **Real-Time Log Monitoring:** Monitors new entries in `/var/log/auth.log`.
- **Alert Management:** Stores detected security events and alerts in an SQLite database.
- **Local Web Dashboard:** Displays event counts, alert counts, detection types, source IPs, and severity.
- **Configurable Detection:** Allows adjustment of detection thresholds and monitoring windows.
- **Systemd Integration:** Runs as a Linux background service.

## Project Architecture

The project uses two Linux virtual machines for controlled testing.

| Component | Responsibility |
|---|---|
| Parrot OS | Generates controlled SSH login attempts |
| Ubuntu Server | Target machine and authentication log source |
| LIDAT Engine | Monitors logs and detects suspicious activity |
| SQLite | Stores events and alerts |
| Web Dashboard | Displays security detections |

### Workflow

1. Parrot OS initiates SSH login attempts against Ubuntu.
2. Ubuntu records authentication activity in its system logs.
3. LIDAT monitors new authentication log entries.
4. The detection engine identifies suspicious patterns.
5. Events and alerts are stored in SQLite.
6. The dashboard displays detected activity.

## Technologies Used

- Linux (Ubuntu Server and Parrot OS)
- Python 3
- Bash / Shell Scripting
- OpenSSH
- SQLite
- HTML
- CSS
- JavaScript
- systemd
- UTM Virtualization

## Detection Rules

| Detection | Default Threshold | Severity |
|---|---|---|
| SSH Brute Force | 5 failures within 120 seconds | HIGH |
| Repeated Sudo Failures | 4 failures within 120 seconds | MEDIUM |
| New User Creation | System log reports account creation | MEDIUM |

Thresholds and monitoring settings can be modified in `config.json`.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/LIDAT.git
cd LIDAT
```

### 2. Install Dependencies

On Ubuntu Server:

```bash
sudo apt update
sudo apt install -y python3 openssh-server rsyslog
```

### 3. Install LIDAT

```bash
chmod +x install.sh
sudo ./install.sh
```

### 4. Start the Monitoring Service

```bash
sudo systemctl enable --now lidat
```

Check service status:

```bash
sudo systemctl status lidat
```

### 5. Access the Dashboard

Open a browser inside the Ubuntu machine:

```text
http://127.0.0.1:8765
```

The dashboard listens on localhost by default.

## Real-World Testing

LIDAT can be tested using two virtual machines on a private lab network.

- Ubuntu Server acts as the target.
- Parrot OS acts as the testing machine.

From Parrot OS, initiate controlled SSH login failures against your own Ubuntu VM:

```bash
ssh wronguser@UBUNTU_IP
```

For automated testing, `sshpass` can be used to submit a small number of intentionally incorrect login attempts.

Verify actual authentication records on Ubuntu:

```bash
sudo grep "Failed password" /var/log/auth.log | tail -n 15
```

Refresh the LIDAT dashboard to view the resulting detection.

**Testing must only be performed against systems you own or have explicit permission to test.**

## Configuration

Configuration is available in:

```text
lidat/config.json
```

Default settings:

```json
{
  "auth_log": "/var/log/auth.log",
  "database": "/var/lib/lidat/lidat.db",
  "dashboard_host": "127.0.0.1",
  "dashboard_port": 8765,
  "ssh_threshold": 5,
  "sudo_threshold": 4,
  "window_seconds": 120,
  "alert_cooldown_seconds": 300,
  "poll_seconds": 1
}
```

## Project Structure

```text
LIDAT/
│
├── lidat/
│   ├── monitor.py
│   └── config.json
│
├── systemd/
│   └── lidat.service
│
├── docs/
│   └── TESTING_CHECKLIST.md
│
├── install.sh
├── start.sh
├── stop.sh
└── README.md
```

## Useful Commands

Check LIDAT:

```bash
sudo systemctl status lidat
```

Restart LIDAT:

```bash
sudo systemctl restart lidat
```

Stop
