---
layout: post
title: "Easily Importing distros in to WSL"
date: 2022-12-18 19:20
last_modified_at: 2026-12-31 18:00
---

Did you know you can take a docker container and WSL it?

We won't go over [installing WSL](https://learn.microsoft.com/en-us/windows/wsl/install) here, but either 1 or 2 works.

# Quick How To

Lets say we want debian bookworm

From an existing Linux install (`docker` works as well as `podman`), changing 
`WIN_USER` to your Windows username:

```bash
export CONTAINER='debian:bookworm'
export WIN_USER='imranh'
export CONTAINER_ID=$(podman create "$CONTAINER")
podman export "$CONTAINER_ID" > "/mnt/c/Users/$WIN_USER/debian-bookworm.tar"
podman rm "$CONTAINER_ID"
```

Then from Windows/Powershell:

```powershell
wsl.exe --import debian-bookworm "$env:USERPROFILE\debian-bookworm" "$env:USERPROFILE\debian-bookworm.tar" --version 2
```

* First arg is the distro name
* Second arg is the folder in which to store the distro
* Third arg is the source .tar file for the distro

And start it with:

```powershell
wsl.exe --distribution debian-bookworm
```

# Setting a different User

You'll be root by default. Inside the new distro (container images are pretty bare so 
`sudo` needs installing):

```bash
apt update && apt install sudo
export NEW_USER=imranh
useradd -m -G sudo -s /bin/bash "$NEW_USER"
passwd "$NEW_USER"
```

```bash
echo -e "[user]\ndefault=$NEW_USER" >> /etc/wsl.conf
```

Then terminate the distro (see below) and start it again for it to take effect.


# Useful WSL Commands

## List all WSL Instances/Distros

```powershell
wsl --list --all --verbose
```

## Stop one instance

```powershell
wsl --terminate <name>
```

## Stop everything

This stops **all** your distros and the WSL VM itself:

```powershell
wsl --shutdown
```

## Delete WSL Instance

**This deletes all the files in the distro**, there's no undo:

```powershell
wsl --unregister <name>
```
