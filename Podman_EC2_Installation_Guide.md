### 🐳 To Install Podman on Your Amazon EC2 Linux Instance
<em>https://podman.io/getting-started/installation</em>

---

#### ✅ Prerequisites

- Amazon EC2 instance running **Amazon Linux 2**
- Ports opened if required (for containerized apps)
- SSH access to the instance

---

#### 🔍 Step 1: Update Your System

```bash
sudo yum update -y
```

---

#### 📦 Step 2: Enable EPEL Repository

```bash
sudo amazon-linux-extras enable epel
sudo yum clean metadata
sudo yum install -y epel-release
```

---

#### 🧰 Step 3: Install Podman

```bash
sudo yum install -y podman
```

---

#### ✅ Step 4: Verify Podman Installation

```bash
podman --version
```

Expected output (example):

```
podman version 4.x.x
```

---

#### 🚀 Step 5: Run a Test Container (Optional)

To test Podman is working:

```bash
podman run --rm docker.io/library/alpine echo "Podman is working!"
```

Expected output:

```
Podman is working!
```

---

#### 🛠️ Step 6: Run Podman Without Sudo (Optional)

If you want to run containers as a non-root user:

```bash
sudo usermod -aG wheel ec2-user
```

Then logout and re-login.
