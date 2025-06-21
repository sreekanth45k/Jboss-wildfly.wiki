### 🐳 To Install Podman on RedHat and Ubuntu Linux Systems
<em>https://podman.io/getting-started/installation</em>

---

## ✅ Prerequisites

- A running system with **RedHat 8/9** or **Ubuntu 20.04+**
- Internet access to fetch packages
- Sudo privileges for installing software

---

## 🔴 RedHat (RHEL 8/9)

---

#### 🔍 Step 1: Update the System

```bash
sudo dnf update -y
```

---

#### 📦 Step 2: Enable the Required Repository (for RHEL 8)

```bash
sudo dnf module enable -y container-tools
```

> On RHEL 9, this may be enabled by default.

---

#### 🧰 Step 3: Install Podman

```bash
sudo dnf install -y podman
```

---

#### ✅ Step 4: Verify Podman Installation

```bash
podman --version
```

Expected output:

```
podman version 4.x.x
```

---

## 🟢 Ubuntu (20.04/22.04+)

---

#### 🔍 Step 1: Update the System

```bash
sudo apt update -y
sudo apt upgrade -y
```

---

#### 📦 Step 2: Install Podman

```bash
sudo apt install -y podman
```

---

#### ✅ Step 3: Verify Podman Installation

```bash
podman --version
```

Expected output:

```
podman version 4.x.x
```

---

## 🚀 Test Podman (Optional)

Try running a test container:

```bash
podman run --rm docker.io/library/alpine echo "Podman is working!"
```

Expected output:

```
Podman is working!
```

---

## 🛠️ Run Podman Without Sudo (Optional)

To allow the current user to run Podman without `sudo`:

```bash
sudo usermod -aG wheel $USER  # On RedHat
sudo usermod -aG podman $USER  # On Ubuntu (if needed)
```

Then logout and log back in.


