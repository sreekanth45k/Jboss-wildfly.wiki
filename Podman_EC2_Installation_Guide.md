### 🐳 Install Podman Static Binaries on Amazon Linux 2 and Amazon Linux 2023

1. Check Your Amazon Linux Version
First, verify which version of Amazon Linux you're running:
cat /etc/os-release

<em>The following steps apply to both Amazon Linux 2 and Amazon Linux 2023, as the static binaries are distribution-agnostic.</em>

---

#### 📦 Step 1: Download Podman Static Binaries

```bash
curl -fsSL -o podman-linux-amd64.tar.gz https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz
```

This downloads the latest Podman static binary tarball for AMD64 architecture (common for EC2 instances).

---

#### 📂 Step 2: Extract the Tarball

tar -xzf podman-linux-amd64.tar.gz
```

This unpacks the binaries into a directory named `podman-linux-amd64`.

---

#### 📁 Step 3: Install Binaries

ls
podman-linux-amd64 | podman-linux-amd64.tar.gz
sudo mv podman-linux-amd64 podman
🧹Clean Up Installation Files. This removes temporary files to free up disk space.
sudo rm -rf podman-linux-amd64
ls
podman
```

This podman-linux-amd64 moved to podman 

---

#### ✅ Step 4: Verify Installation

podman --version
```

Expected output:

```
podman version 5.3.0
```

---

#### 🚀 Step 5: Test Podman Functionality

podman run --rm docker.io/library/hello-world
```

This pulls and runs a test container to confirm Podman is working.
---

### 📌 Note on DNF/YUM Differences

Check Your Amazon Linux Version
First, verify which version of Amazon Linux you're running:
cat /etc/os-release

If it says Amazon Linux 2023, follow the steps below.

If it says Amazon Linux 2, see the alternative instructions.

🐳 To Install Podman on Your Amazon EC2 Linux Instance
<em>https://podman.io/getting-started/installation</em>

✅ Prerequisites
Amazon EC2 instance running Amazon Linux 2

Ports opened if required (for containerized apps)

SSH access to the instance

🔍 Step 1: Update Your System
bash
Copy
Edit
sudo yum update -y
📦 Step 2: Enable EPEL Repository
bash
Copy
Edit
sudo amazon-linux-extras enable epel
sudo yum clean metadata
sudo yum install -y epel-release
🧰 Step 3: Install Podman
bash
Copy
Edit
sudo yum install -y podman
✅ Step 4: Verify Podman Installation
bash
Copy
Edit
podman --version
Expected output (example):

nginx
Copy
Edit
podman version 4.x.x


### 📌 Note on DNF/YUM Differences

- **Amazon Linux 2** uses `yum`, which is a front-end for `rpm`.
- **Amazon Linux 2023** uses `dnf`, a more modern version of `yum`.
- Static binaries installation is **independent** of package managers like `yum` or `dnf`.


