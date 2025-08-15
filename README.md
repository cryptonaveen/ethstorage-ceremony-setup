# Ethstorage-ceremony-setup

## Requirements

1. Ubuntu 22.04 VPS (2 vCPU, 4GB RAM, 30GB+ SSD recommended)
2. GitHub account (for authentication)

   → Account age: ≥ 1 month

   → At least 1 public repository

   → Follow ≥ 5 accounts & have ≥ 1 follower

 ## Follow this guide

### 1. Update & Install Dependencies

```
apt update && apt upgrade -y
apt install -y curl git build-essential
```

### 2. Install Node.js v18 & npm v9.2

```
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt install -y nodejs
npm install -g npm@9.2
```

### 3.  Check Versions

```
node -v
npm -v
```

### 4. Create Temporary Directory
```
mkdir ~/trusted-setup-tmp && cd ~/trusted-setup-tmp
```

### 5. Install Phase2 CLI
```
npm install -g @p0tion/phase2cli
```


### 6.  Verify CLI Installation
```
phase2cli --version
```

### 7. Authenticate with GitHub
```
phase2cli auth
```

→ Follow the browser link shown in the terminal

→ Login to GitHub & authorize to access your account

→ Return back to terminal

### 8. Contribute to the Ceremony
```
screen -S ceremony
```
```
phase2cli contribute -c ethstorage-v1-trusted-setup-ceremony
```
Now wait in the queue, and when your turn comes, complete the ceremony.

### 9. Cleanup After Contribution

```
phase2cli clean
phase2cli logout
cd ~ && rm -rf ~/trusted-setup-tmp
```

## Useful commands

### Reattach screen
```
screen -r ceremony
```
Detaching screen CTLR + A + D

Done ✅

check here for detailed guide: https://x.com/CryptoNaveeen
