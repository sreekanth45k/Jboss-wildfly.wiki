### 🐳 Install Podman Static Binaries on Amazon Linux 2 and Amazon Linux 2023
Podman is not in the default Amazon Linux 2 repositories.


<em>The following steps apply to both Amazon Linux 2 and Amazon Linux 2023, as the static binaries are distribution-agnostic.</em>
---

### Check OS Version

cat /etc/os-release
Look for NAME="Amazon Linux" VERSION="2" or VERSION="2023".

Amazon Linux Context:
Amazon Linux 2: RHEL-based, uses yum (e.g., sudo yum install podman).
Amazon Linux 2023: Fedora-based, uses dnf (e.g., sudo dnf install podman).

---------------------------------------------------------------------------------------------------------------------------------------------------------

### If you see this installation process on somewhere! follow these steps
THis epel doesn't work. because Podman is pre-packaged – No need for EPEL.Uses dnf instead of yum (like Fedora/RHEL 9).
[ sudo amazon-linux-extras enable epel
sudo yum install -y epel-release ]

---------------------------------------------------------------------------------------------------------------------------------------------------------

Alternative: Install Podman Static Binaries (if Repos Fail)
---

#### 📦 Step 3: Download Podman Static Binaries, Extract Binaries

curl -fsSL -o podman-linux-amd64.tar.gz https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz
ls
podman-linux-amd64 | podman-linux-amd64.tar.gz
sudo mv podman-linux-amd64 podman
Clean Up Installation Files. This removes temporary files to free up disk space.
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

- **Amazon Linux 2** uses `yum`, which is a front-end for `rpm`.
- **Amazon Linux 2023** uses `dnf`, a more modern version of `yum`.
- Static binaries installation is **independent** of package managers like `yum` or `dnf`.


