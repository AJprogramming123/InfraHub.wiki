# **Ubuntu Desktop 24.04 Autoinstall Guide**

This project provides a fully automated installation workflow for **Ubuntu Desktop 24.04 LTS (Noble Numbat)** using the `autoinstall.yaml` system. Beginning with **Ubuntu 24.04.1**, the Desktop installer fully supports the same autoinstall features previously available only on Ubuntu Server.

This guide explains how to prepare your bootable media, configure your autoinstall file, and run a hands-free installation.

---

## **Features**

* Fully automated Ubuntu Desktop installation
* Preconfigured administrator (sudo) user
* SSH server installation (required for Ansible and remote provisioning)
* Automatic locale, timezone, keyboard layout, and basic network handling
* Post-installation commands for service configuration
* Error-handling commands for debugging failed installations

---

## **Prerequisites**

* **Ubuntu Desktop 24.04.1 ISO** or newer
* **USB drive** or secondary storage for `autoinstall.yaml`
* **SSH key pair** for passwordless authentication
* **Linux environment or WSL** for ISO manipulation and creation

---

## **Step 1: Generate a Password Hash**

Ubuntu autoinstall requires storing a hashed password, not a plaintext one.

Run:

```bash
openssl passwd -6
```

Copy the resulting hash into the `password:` field inside your autoinstall file.

---

## **Step 2: Prepare SSH Keys**

Ensure your SSH public key is available on your machine. Insert it into the `authorized-keys` section:

```yaml
ssh:
  install-server: True
  authorized-keys:
    - ssh-ed25519 AAAAC3Nzac user@host
  allow-pw: false
```

This enables passwordless authentication and disables password login for enhanced security.

---

## **Step 3: Create a Bootable Autoinstall ISO (WSL or Linux)**

Create a workspace:

```bash
mkdir -p ~/autoinstall
```

Copy the Ubuntu ISO:

```bash
cp /mnt/c/Path/To/UbuntuISO.iso ~/autoinstall
```

Install ISO generation tools:

```bash
sudo apt update
sudo apt install -y genisoimage
```

Generate a new ISO:

```bash
genisoimage -o ~/autoinstall.iso -V AUTOINSTALL -r -J ~/autoinstall
```

Export the ISO back to Windows:

```bash
cp ~/autoinstall.iso /mnt/c/Path/To/Output
```

---

## **Step 4: Preinstallation Phase**

During installation:

1. Skip normal questions until the autoinstall detection appears.
2. Find your autoinstall USB/device:

```bash
lsblk
sudo su
mkdir -p /media/autoinstall
mount /dev/sdb /media/autoinstall
ls /media/autoinstall
```

You should see:

```
autoinstall.yaml
```

If the installer requires a manual path, use:

```
file:///media/autoinstall/autoinstall.yaml
```

---

## **Step 5: Using Autoinstall**

Boot the Ubuntu ISO.

If the installer doesn't automatically detect your autoinstall file:

1. Press: **Ctrl+Alt+F2**
2. Mount your external media
3. Run `lsblk -f` to confirm the device path
4. Reboot to the GRUB menu
5. Edit the Linux line and append:

```
subiquity.autoinstallpath=/media/ubuntu/CONFIG/autoinstall.yaml
```

---

## **Step 6: Example autoinstall.yaml**

Below is a complete, properly structured configuration:

```yaml
# Use spaces only — no tabs
autoinstall:
  version: 1

  identity:
    realname: "Your Name"
    username: username
    password: "<generated-hash>"
    hostname: computer-name
    group: sudo

  # Display network configuration during setup
  interactive-sections:
    - network

  keyboard:
    layout: "us"

  locale: "en_US.UTF-8"
  timezone: "America/New_York"

  ssh:
    install-server: True
    authorized-keys:
      - ssh-ed25519 AAAAC3Nzac user@host
    allow-pw: false

  # Commands executed before installation begins
  early-commands:
    - sudo apt update -y && sudo apt upgrade -y

  # Reboot automatically after installation completes
  shutdown: reboot

  # Commands executed if installation fails
  error-commands:
    - tar -czf /installer-logs.tar.gz /var/log/installer
    - journalctl -b > /installer-journal.log

  # Commands executed after installation finishes successfully
  late-commands:
    - sudo apt update -y && sudo apt upgrade -y
    - sudo systemctl start sshd
    - sudo systemctl enable sshd
    - sudo systemctl restart sshd
    - firewall-cmd --service=ssh --permanent
    - firewall-cmd --reload
```

---

## **Notes**

* Desktop ISOs do **not** include `openssh-server` by default; internet access is needed.
* Using one preconfigured sudo user streamlines automated deployment.
* `late-commands` can be expanded for custom configuration, Ansible prep, imaging, etc.

---

## **References & Further Reading**

* Canonical Autoinstall Quick Start Guide
* Canonical Autoinstall Reference
* SSH Key Generation Guide
* Subiquity 24.04.1 Release Notes
* Autoinstall Video Walkthrough
