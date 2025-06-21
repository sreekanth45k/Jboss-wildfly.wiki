Installation Process
The following steps apply to both Amazon Linux 2 and Amazon Linux 2023, as the static binaries are distribution-agnostic.
Download Podman Static Binaries:
bash

curl -fsSL -o podman-linux-amd64.tar.gz https://github.com/mgoltzsche/podman-static/releases/latest/download/podman-linux-amd64.tar.gz

Downloads the latest Podman static binary tarball for AMD64 architecture (common for EC2 instances).

Extract the Tarball:
bash

tar -xzf podman-linux-amd64.tar.gz

Unpacks the binaries into a directory named podman-linux-amd64.

Install Binaries:
bash

sudo cp -r podman-linux-amd64/usr podman-linux-amd64/etc /

Copies Podman binaries to /usr and configuration files to /etc.

Verify Installation:
bash

podman --version

Expected Output: podman version 5.3.0 or similar, depending on the latest release.

Test Podman Functionality:
bash

podman run --rm docker.io/library/hello-world

Pulls and runs a test container to confirm Podman works.

Clean Up Installation Files:
bash

rm -rf podman-linux-amd64 podman-linux-amd64.tar.gz

Removes temporary files to free disk space.

Uninstallation (Optional)
To remove Podman static binaries:
bash

sudo rm -rf /etc/containers/* /usr/lib/systemd/system/podman* /usr/lib/systemd/user/podman* /usr/local/bin/{crun,fuse-overlayfs

