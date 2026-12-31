---
layout: post
title: "Debian Testing on WSL1: Failed to read 'basic.conf'"
date: 2026-12-31 17:36
---

I have a Debian testing distro on WSL1 (a bit of an odd combo, I know) and `apt upgrade` 
kept falling over with this:

```
Setting up systemd-standalone-sysusers (262.2-1) ...
Failed to read 'basic.conf': No such file or directory
dpkg: error processing package systemd-standalone-sysusers (--configure):
 installed systemd-standalone-sysusers package postinst maintainer script subprocess failed with exit status 1
dpkg: dependency problems prevent configuration of openssh-client:
 openssh-client depends on systemd | systemd-standalone-sysusers | systemd-sysusers; however:
  ...
Errors were encountered while processing:
 systemd-standalone-sysusers
 openssh-client
```

**TL;DR:** the file is there, systemd just doesn't work on WSL1 any more. Use 
`opensysusers` instead:

```bash
sudo apt install opensysusers
```

That removes `systemd-standalone-sysusers` and finishes setting up `openssh-client`.


# Why WSL1?

I don't like the VHD. WSL2 keeps your whole distro in a disk image, and managing one of 
those sucks compared to just using the native Windows filesystem, particularly around 
storage space. With WSL1 your files are just files on your Windows drive, so there's no 
image to grow, shrink or otherwise think about. Delete something and you get the space 
back.


# What's going on?

`openssh-client` needs a `_ssh` group, and Debian uses a tool called `systemd-sysusers` 
to make it. You need that tool even if you don't run systemd, which is why there's a 
standalone package of it.

The error is a lie, `/usr/lib/sysusers.d/basic.conf` exists. Turning on debug logging 
gets you the real one:

```
# SYSTEMD_LOG_LEVEL=debug systemd-sysusers basic.conf
...
statx() did not return either STATX_MNT_ID or STATX_MNT_ID_UNIQUE.
statx() did not return either STATX_MNT_ID or STATX_MNT_ID_UNIQUE.
statx() did not return either STATX_MNT_ID or STATX_MNT_ID_UNIQUE.
statx() did not return either STATX_MNT_ID or STATX_MNT_ID_UNIQUE.
Failed to read 'basic.conf': No such file or directory
```

There's 4 folders it looks for config in, and it fails to check each of them. It 
ignores that, ends up with nowhere left to look, and tells you the file doesn't exist.

`statx` is how a program asks the kernel about a file. `STATX_MNT_ID` is the bit that 
says which mount it's on, and it needs Linux 5.10. systemd used to have a workaround for 
older kernels but 
[took it out](https://github.com/systemd/systemd/commit/7ecfa87c56f2523141e11694577df8a380694598) 
in version 260, as they don't support anything older than 5.10 now.

WSL1 doesn't have a real Linux kernel, it's Windows pretending to be one:

```
$ uname -r
4.4.0-26100-Microsoft
```

It doesn't have `statx` at all. glibc covers for that by faking it with the older calls, 
but they can't tell you the mount ID.

It's not just WSL1, the [Debian bug](https://bugs.debian.org/1133069) was opened by 
someone building containers on an old 5.4 kernel, and 
[gVisor](https://github.com/google/gvisor/issues/12842) had it too.


# Can't I just give it the full path?

Nice try. It finds the file and then hits the next problem:

```
# systemd-sysusers /usr/lib/sysusers.d/basic.conf
Failed to take /etc/passwd lock: Invalid argument
```

That's [another thing](https://github.com/microsoft/WSL/issues/10397) WSL1 doesn't 
support. `opensysusers` does the same job without needing either of them.


# Starting from scratch

If you're setting up a new distro it's worse. By default `apt install openssh-client` 
picks the full `systemd` package, and I ended up with 7 broken packages.

Import it as normal, see [Easily Importing distros in to WSL]({% post_url 2022-12-18-wsl-linux-distros %}), 
but with `debian:testing` and `--version 1`. Then before you install anything else, tell 
apt to never pick the ones that don't work:

```bash
cat > /etc/apt/preferences.d/no-systemd <<EOF
Package: systemd systemd-standalone-sysusers
Pin: release *
Pin-Priority: -1
EOF
```

Now `apt install openssh-client` goes and gets `opensysusers` by itself.

It's worth doing on an existing distro as well. I'd already fixed this once back in May, 
and then in August I managed to swap `systemd-standalone-sysusers` back in while trying 
to fix a broken `apt upgrade`.

If you've already got the 7 broken packages, `apt install opensysusers` sorts that out 
too, it removes `systemd` for you.


# Notes

* Tested with Debian testing as of 31/12/2026: systemd 262.2-1, opensysusers 0.7.5-1 and 
openssh-client 10.6p2-2.

* If you've got an older `opensysusers` (I had 0.7.3) you might also get 
`chgrp: invalid group: '_ssh'`. Run `groupadd -r _ssh` and try again. I didn't need to 
with 0.7.5.

* Anything that properly needs `systemd` isn't going to install. That was never going to 
work on WSL1 anyway.

* WSL2 has a real kernel so doesn't have any of these problems. If you don't mind the 
disk image, that's the actual fix.

Hope that helps :)
