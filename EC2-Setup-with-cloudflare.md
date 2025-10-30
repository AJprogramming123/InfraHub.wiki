Perfect — you want this turned into a **structured, complete GitHub Wiki-style documentation** that reads like something you could open months from now and immediately remember *how and why* everything was done. Below is a fully organized version with clear sections, code blocks, notes, explanations, and troubleshooting details.

---

# 🧠 EC2 Connection with Cloudflare

> **Purpose:**
> Documenting the full process of connecting an **AWS EC2 instance** to the internet securely using **Cloudflare Tunnel**, **AWS Session Manager**, and a **Namecheap domain**.
> This guide includes installation, DNS setup, and troubleshooting notes for future reference.

---

## 📦 1. Initial Cloudflare Setup

### Step 1: Update and Install `cloudflared`

```bash
sudo yum update -y
sudo yum install -y cloudflared
```

> ⚙️ **Why:**
> Keeping the system up-to-date ensures compatibility and security.
> The `cloudflared` daemon allows a Cloudflare tunnel to securely route external traffic to your EC2 instance — without opening ports.

---

## 🌐 2. Domain Transfer to Cloudflare

Since the domain was purchased on **Namecheap**, you’ll need to move DNS management to Cloudflare.

### Steps:

1. **Log in to Namecheap**
2. Navigate to:

   * `Dashboard` → `Domain List` → `Custom DNS`
3. Replace existing nameservers with the ones Cloudflare provides (shown during onboarding):

   Example:

   ```
   autumn.ns.cloudflare.com
   fred.ns.cloudflare.com
   ```

> ⚙️ **Why:**
> Cloudflare must manage your DNS records for the tunnel to work.
> The tunnel maps your custom domain (e.g., `infrahub.me`) to a hidden Cloudflare endpoint, protecting your EC2 instance from public exposure.

---

## 💻 3. Cloudflared Configuration on EC2

Once inside the EC2 instance, create the tunnel configuration file:

```bash
sudo nano /root/.cloudflared/config.yml
```

Add the configuration (this will vary depending on tunnel name and credentials).
The file typically includes tunnel name, credentials file, and ingress rules.

---

## 🔒 4. Connecting via AWS Session Manager

### Problem:

You can’t directly SSH or connect to `127.0.0.1:6000` from your home system because **AWS Session Manager** uses secure connections **inside AWS**, not between your local machine and the EC2’s private IP.

So, we need to set up **Session Manager locally** on Windows.

---

### Step 1: Install the Session Manager Plugin

Download from AWS docs:
🔗 [https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)

After installation, you’ll have a file like:

```
session-manager-plugin.exe
```

---

### Step 2: Add to System PATH

1. Press **Win + S** → search *“Environment Variables”*
2. Go to:

   * **System Variables** → **Path** → **Edit** → **New**
3. Add the folder path where `session-manager-plugin.exe` is stored.

*(The variable name doesn’t matter — this step just allows Windows to find the command globally.)*

---

### Step 3: Verify Installation

```bash
session-manager-plugin
```

If the plugin is installed correctly, it will output usage information.

---

### Step 4: Start an SSM Session

List available EC2 instances:

```bash
aws ssm describe-instance-information
```

Start the session:

```bash
aws ssm start-session --target <instance-id>
```

---

## 🌩️ 5. Cloudflare Tunnel Authentication

Authenticate your EC2 instance to your Cloudflare account:

```bash
cloudflared tunnel login
```

> 🗝️ This will open a browser window (or give you a URL to paste into your browser) to authorize your tunnel.
> On success, it creates the file:
>
> ```
> ~/.cloudflared/cert.pem
> ```

---

## 🧱 6. Create and Run the Tunnel

### Create a Tunnel

```bash
cloudflared tunnel create opscenter-backend
```

This generates a **tunnel ID** and a **credentials file** in:

```
~/.cloudflared/
```

---

### Run Automatically (Service Mode)

```bash
sudo cloudflared service install
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

### Run Manually

```bash
sudo cloudflared tunnel run opscenter-backend
```

---

## 🧭 7. DNS Configuration

Inside Cloudflare Dashboard → **DNS** → **Records**

Create two CNAME records:

| Name       | Type  | Target                         |
| ---------- | ----- | ------------------------------ |
| `@` (root) | CNAME | `<tunnel-id>.cfargotunnel.com` |
| `www`      | CNAME | `<tunnel-id>.cfargotunnel.com` |

> ⚙️ **Why:**
> These records map your public domain (`infrahub.me` and `www.infrahub.me`) to the Cloudflare-managed tunnel endpoint, not your EC2’s IP.

---

## 🧰 8. Troubleshooting Notes

### ❌ Error: `ERR_NAME_NOT_RESOLVED`

> “This site can’t be reached — infrahub.me’s server IP address could not be found.”

✅ **Fix Checklist:**

1. Verify the DNS records exist in Cloudflare.
2. Make sure the tunnel is running (`sudo systemctl status cloudflared`).
3. Confirm Cloudflare’s nameservers are active in Namecheap.
4. Restart tunnel:

   ```bash
   sudo systemctl restart cloudflared
   ```

---

## 🧩 9. Development & Port Forwarding

If your web app runs on a port (e.g., Flask app on port 5000), use AWS Session Manager’s **port forwarding**.

Open a port forwarding session:

```bash
aws ssm start-session --target <instance-id> \
--document-name AWS-StartPortForwardingSession \
--parameters "{\"portNumber\":[\"5000\"],\"localPortNumber\":[\"5000\"]}"
```

> ⚙️ **Why:**
> This securely forwards local port `5000` to the EC2’s port `5000`, letting you access the app via `http://127.0.0.1:5000` from your local browser.

In a **separate terminal**, start a normal session for control:

```bash
aws ssm start-session --target <instance-id>
```

---

## 📁 10. Directory Summary

| Path                                      | Description                    |
| ----------------------------------------- | ------------------------------ |
| `/root/.cloudflared/config.yml`           | Tunnel configuration file      |
| `~/.cloudflared/cert.pem`                 | Cloudflare account certificate |
| `~/.cloudflared/<tunnel-id>.json`         | Tunnel credentials             |
| `/etc/systemd/system/cloudflared.service` | Systemd service for auto-run   |

---

## 📘 11. Common Commands Reference

```bash
# Start tunnel manually
sudo cloudflared tunnel run opscenter-backend

# Check tunnel logs
sudo journalctl -u cloudflared -f

# Restart Cloudflared service
sudo systemctl restart cloudflared

# List all tunnels
cloudflared tunnel list

# Delete a tunnel
cloudflared tunnel delete <name>
```

---

## 🧠 Key Takeaways

* **Cloudflare Tunnel** removes the need to open inbound ports on EC2.
* **Namecheap → Cloudflare DNS** transfer is essential for domain mapping.
* **Session Manager Plugin** allows secure CLI access from Windows.
* Use **port forwarding** for local development without exposing your instance.
* Always verify DNS and Cloudflare status when encountering name resolution errors.

---

Would you like me to format this into **Markdown (.md)** so you can copy it directly into your GitHub Wiki (with headings, code blocks, and links properly styled)?
