# Avahi Daemon (mDNS / Zeroconf)

## Overview

`avahi-daemon` is a system service that enables **mDNS (Multicast DNS)** and **Zeroconf networking** on Linux systems.

It allows devices on the same local network to:

- Discover each other automatically
- Resolve hostnames without a DNS server
- Access machines using `.local` domains

Example:

```sh
ssh user@robot.local
````

Instead of:

```sh
ssh user@192.168.1.42
```

---

## Installation

### Ubuntu / Debian

```sh
sudo apt update
sudo apt install avahi-daemon avahi-utils
```

---

## Enable and Start Service

```sh
sudo systemctl enable avahi-daemon
sudo systemctl start avahi-daemon
```

Verify status:

```sh
systemctl status avahi-daemon
```

---

## Basic Usage

### Resolve Local Hostnames

Once running, any device with Avahi can be reached via:

```sh
hostname.local
```

Example:

```sh
ping robot.local
```

---

### Discover Devices on Network

```sh
avahi-browse -a
```

This lists all advertised services via mDNS.

---

### Resolve Specific Host

```sh
avahi-resolve -n robot.local
```

---

## Setting Hostname

To define your device name:

```sh
sudo hostnamectl set-hostname robot
```

After reboot or service restart:

```sh
sudo systemctl restart avahi-daemon
```

The device will be reachable at:

```sh
robot.local
```

---

## Use Case (Robotics)

In robotics environments (ROS 2, embedded systems, SBCs):

* Avoid hardcoding IP addresses
* Simplify SSH access
* Enable dynamic network setups

Example:

```sh
ssh ubuntu@turtlebot.local
```

---

## Troubleshooting

### Host not resolving

* Ensure both devices are on the same network
* Verify service is running:

  ```sh
  systemctl status avahi-daemon
  ```

---

### Firewall issues

Allow mDNS traffic:

```sh
sudo ufw allow 5353/udp
```

---

### Name conflicts

If multiple devices share the same hostname:

```
robot.local
robot-2.local
```

---

## Notes

* Uses UDP port 5353
* Works only within local network (no routing)
* No external DNS dependency required