### 🐳 Install Podman Static Binaries on Amazon Linux 2 and Amazon Linux 2023

### First, verify which version of Amazon Linux you're running:
cat /etc/os-release

<em>The following steps apply to both Amazon Linux 2 and Amazon Linux 2023, as the static binaries are distribution-agnostic.</em>

---

#### 📦 Step 1: Download Podman Static Binaries

curl -fsSL -o podman-linux-amd64.tar.gz https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz
```

This downloads the latest Podman static binary tarball for AMD64 architecture (common for EC2 instances).

---

#### 📂 Step 2: Extract the Tarball

tar -xzf podman-linux-amd64.tar.gz
ls
podman-linux-amd64 | podman-linux-amd64.tar.gz

sudo mv podman-linux-amd64 podman
ls
podman-linux-amd64.tar.gz | podman

rm -rf podman-linux-amd64.tar.gz 
ls
podman
```

This unpacks the binaries into a directory named `podman-linux-amd64`.

---

#### 📁 Step 3: extract tar.gz

ls
podman-linux-amd64 | podman-linux-amd64.tar.gz

sudo mv podman-linux-amd64 podman
ls
podman-linux-amd64.tar.gz | podman

rm -rf podman-linux-amd64.tar.gz 
ls
podman
```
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

- **Amazon Linux 2** uses `yum`, which is a front-end for `rpm`.
- **Amazon Linux 2023** uses `dnf`, a more modern version of `yum`.
- Static binaries installation is **independent** of package managers like `yum` or `dnf`.

