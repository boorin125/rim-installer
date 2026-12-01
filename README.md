# RIM System installer

Install RIM System on a new Linux server (into the current folder):

```bash
mkdir -p ~/rim && cd ~/rim
curl -fsSL https://raw.githubusercontent.com/boorin125/rim-installer/main/install.sh -o install.sh
bash install.sh
```

A license key from the vendor is required. These files only install and update the software;
the application itself is proprietary (Copyright (c) 2026 Rachaseth Damrongsuphaphat, all rights reserved)
and is licensed to customers under a separate signed agreement.

This repository is generated from the private rim-system repository - do not edit here.
