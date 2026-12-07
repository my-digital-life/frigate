# Frigate NVR on Ubuntu Server 26.04

This guide installs Docker and Docker Compose on a fresh Ubuntu Server 26.04 system.

## Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

Reconnect after the reboot.

## Install Docker Prerequisites

```
## probably already installed not needed
```

```bash
sudo apt install -y \
    ca-certificates \
    curl \
    gnupg
```

## Create Docker Keyring Directory

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

## Download Docker GPG Key

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

## Set Key Permissions

```bash
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

## Add Docker Repository

```bash
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## Install Docker Engine

```bash
sudo apt update && sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

## Verify Docker

```bash
docker --version
docker compose version
```

## Test Docker

```bash
sudo docker run hello-world
```

## Allow Docker Without sudo

```bash
sudo usermod -aG docker $USER
```

Reboot:

```bash
sudo reboot
```

Verify:

```bash
docker ps
```

## Configure Docker to Start at Boot

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Verify:

```bash
sudo systemctl status docker
```
