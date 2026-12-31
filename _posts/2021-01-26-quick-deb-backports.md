---
layout: post
title: "My quick and dirty notes on building deb backports"
date: 2021-01-26 19:45
last_modified_at: 2026-12-31 18:00
---

Tired of Googling and not doing this enough to remember so here's my notes, using 
`htop` as an example.

Run it all on the Debian release you're building **for**, a container is ideal.

1. Install the tools

   ```bash
   sudo apt install devscripts equivs
   ```

2. Grab the sources (get the current `.dsc` link from the package's page on 
[packages.debian.org](https://packages.debian.org/sid/htop)) and go into the folder 
it makes

   ```bash
   dget http://deb.debian.org/debian/pool/main/h/htop/htop_3.5.3-1.dsc
   cd htop-3.5.3
   ```

3. Install build dependencies

   ```bash
   sudo mk-build-deps --install --remove
   ```

4. Bump the package version

   ```bash
   dch --bpo
   ```

5. Build the deb! ([apt-file](https://wiki.debian.org/apt-file) might help if it 
complains about missing files)

   ```bash
   dpkg-buildpackage -b --no-sign
   ```

The `.deb` ends up in the folder above, install it with:

```bash
sudo apt install ../htop_*.deb
```
