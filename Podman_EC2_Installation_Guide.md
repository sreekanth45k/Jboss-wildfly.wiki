### 🐳 Install Podman Static Binaries on Amazon Linux 2 and Amazon Linux 2023

<em>The following steps apply to both Amazon Linux 2 and Amazon Linux 2023, as the static binaries are distribution-agnostic.</em>

---

#### 📦 Step 1: Download Podman Static Binaries

```bash
curl -fsSL -o podman-linux-amd64.tar.gz https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz
```

This downloads the latest Podman static binary tarball for AMD64 architecture (common for EC2 instances).

---

#### 📂 Step 2: Extract the Tarball

```bash
tar -xzf podman-linux-amd64.tar.gz
```

This unpacks the binaries into a directory named `podman-linux-amd64`.

---

#### 📁 Step 3: Install Binaries

```bash
sudo mv podman-linux-amd64 podman
sudo rm -rf podman-linux-amd64
ls
podman
```

This copies Podman binaries to `/usr` and configuration files to `/etc`.

---

#### ✅ Step 4: Verify Installation

```bash
podman --version
```

Expected output:

```
podman version 5.3.0
```

---

#### 🚀 Step 5: Test Podman Functionality

```bash
podman run --rm docker.io/library/hello-world
```

This pulls and runs a test container to confirm Podman is working.

---

#### 🧹 Step 6: Clean Up Installation Files

```bash
rm -rf podman-linux-amd64 podman-linux-amd64.tar.gz
```

This removes temporary files to free up disk space.

---

### ❌ Uninstallation (Optional)

To remove Podman static binaries:

```bash
sudo rm -rf /etc/containers/* /usr/lib/systemd/system/podman* /usr/lib/systemd/user/podman* /usr/local/bin/{crun,fuse-overlayfs,fusermount3,pasta,pasta.avx2,podman,runc}
```

---

### 📌 Note on DNF/YUM Differences

- **Amazon Linux 2** uses `yum`, which is a front-end for `rpm`.
- **Amazon Linux 2023** uses `dnf`, a more modern version of `yum`.
- Static binaries installation is **independent** of package managers like `yum` or `dnf`.


