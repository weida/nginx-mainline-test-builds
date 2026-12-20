# Nginx Docker Usage Guide

Testing-oriented usage guide for the mainline Docker images published by this repository.

## Important

- These images track upstream mainline quickly
- They are meant for testing, evaluation, and early validation
- Older GitHub releases are not kept forever
- For anything repeatable, pin an explicit version tag instead of `latest`
- Current builds use the latest official OpenSSL release
- Standard images use a minimal `scratch` runtime; `apt`, `dpkg`, `tar`, `sed`,
  and other unused OS utilities are not present in the final image

## 🚀 Quick Start (Choose One)

### Option 1: Instant Start (No Configuration)

Use this for quick testing. For repeatable environments, replace `latest` with a concrete version tag.

**Standard version** (Ubuntu 24.04+, Debian 13+, Fedora 39+; glibc 2.38+):
```bash
docker run -d -p 80:80 caoweida2004/nginx-http3:latest
```

**Compatible version** (Debian 12, Ubuntu 22.04, RHEL/Rocky/Alma 8–9, CentOS 7, Alibaba Cloud Linux 2/3, Ubuntu 20.04, Debian 11; glibc 2.17+):
```bash
docker run -d -p 80:80 caoweida2004/nginx-http3:latest-compat
```

Visit: http://localhost

### Option 2: With Your Website (3 Steps)
```bash
# 1. Create folder and add your website
mkdir my-website && cd my-website
mkdir html
echo "<h1>Hello World</h1>" > html/index.html

# 2. Download docker-compose.yml
curl -O https://raw.githubusercontent.com/weida/nginx-mainline-test-builds/main/examples/basic/docker-compose.yml

# 3. Start
docker-compose up -d
```
Visit: http://localhost

## 📦 Ready-to-Use Examples

Download complete working examples from `examples/` folder:

### 1. Basic HTTP Server (`examples/basic/`)
Simplest setup - just add HTML files
```bash
cd examples/basic
docker-compose up -d
```

### 2. HTTPS Server (`examples/https/`)
HTTPS + HTTP/3 with auto-generated certificate
```bash
cd examples/https
./generate-cert.sh
docker-compose up -d
```

### 3. ECH Shared-Mode Server (`examples/ech/`)
Encrypted Client Hello with `ssl_ech_file` and log-based verification. Requires
Docker Compose and an OpenSSL 4.0+ CLI with `openssl ech`.
```bash
cd examples/ech
OPENSSL_BIN=/path/to/openssl-4 ./test-ech.sh
```

## 📖 Complete Beginner Tutorial

### Step 1: Install Docker
- **Windows/Mac**: Download [Docker Desktop](https://www.docker.com/products/docker-desktop)
- **Linux**: `curl -fsSL https://get.docker.com | sh`

### Step 2: Create Your Project
```bash
mkdir my-nginx
cd my-nginx
```

### Step 3: Create docker-compose.yml

**For modern systems** (Ubuntu 24.04+, Debian 13+, Fedora 39+; glibc 2.38+):
```yaml
version: '3.8'
services:
  nginx:
    image: caoweida2004/nginx-http3:latest
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/local/nginx/html:ro
    restart: unless-stopped
```

**For older systems** (Debian 12, Ubuntu 22.04, RHEL/Rocky/Alma 8–9, CentOS 7, Alibaba Cloud Linux 2/3, Ubuntu 20.04, Debian 11; glibc 2.17+):
```yaml
version: '3.8'
services:
  nginx:
    image: caoweida2004/nginx-http3:latest-compat
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/local/nginx/html:ro
    restart: unless-stopped
```

### Step 4: Add Your Website
```bash
mkdir html
echo "<h1>My Website</h1>" > html/index.html
```

### Step 5: Start Nginx
```bash
docker-compose up -d
```

### Step 6: View Your Site
Open browser: http://localhost

## 🛠️ Common Commands

```bash
# Start nginx
docker-compose up -d

# Stop nginx
docker-compose down

# Restart nginx
docker-compose restart

# View logs
docker-compose logs -f

# Update to latest version
docker-compose pull && docker-compose up -d
```

## 🔧 Customization

### Change Port
Edit `docker-compose.yml`:
```yaml
ports:
  - "8080:80"  # Use port 8080
```

### Add Multiple Pages
```bash
html/
├── index.html
├── about.html
└── contact.html
```

## ❓ Troubleshooting

### "Port already in use"
```bash
# Use different port
docker run -d -p 8080:80 caoweida2004/nginx-http3:latest
```

### "Permission denied"
```bash
# Linux: add sudo
sudo docker-compose up -d
```

### Check if running
```bash
docker ps
```

### View errors
```bash
docker logs <container-name>
```

## 📚 More Examples

See `examples/` folder for:
- HTTPS setup
- ECH setup and verification
- Reverse proxy
- Load balancing
- Custom configuration

## 🔗 Links

- **Examples**: https://github.com/weida/nginx-mainline-test-builds/tree/main/examples
- **GitHub**: https://github.com/weida/nginx-mainline-test-builds
- **Get Help**: https://github.com/weida/nginx-mainline-test-builds/issues

## ✨ Features

- HTTP/2 and HTTP/3 (QUIC)
- TLS 1.3
- OpenSSL 4.0
- Encrypted Client Hello (ECH) example and verification script
- **Post-Quantum Cryptography** (ML-KEM via OpenSSL 4.0+)
- Latest OpenSSL, PCRE2, and zlib
- Multi-architecture (amd64, arm64)
- Multiple glibc versions for compatibility
- Auto-checked daily

## 🔐 Post-Quantum Cryptography

Built-in support for quantum-resistant encryption:
- **ML-KEM-768** (FIPS 203) - Quantum-safe key exchange
- **Hybrid mode** - X25519MLKEM768 (traditional + quantum-safe)
- Automatic fallback for older clients

See [docs/POST-QUANTUM-CRYPTO.md](docs/POST-QUANTUM-CRYPTO.md) for configuration.

## 🔍 Version Selection

**Standard (`latest`):**
- Runtime: scratch/minimal
- glibc: copied from the updated Ubuntu 24.04 builder
- Package-management and archive tools are not present in the final runtime image
- For: Ubuntu 24.04+, Debian 13+, Fedora 39+ (glibc 2.38+)

**Compatible (`latest-compat`):**
- Base: CentOS 7 build + AlmaLinux 8 minimal runtime
- glibc: 2.17+
- Compiler: devtoolset-9 for OpenSSL 4.0 compatibility
- For: Debian 12, Ubuntu 22.04, RHEL/Rocky/Alma 8–9, CentOS 7, Alibaba Cloud Linux 2/3, Ubuntu 20.04, Debian 11

## Runtime Package Policy

The Docker images are intended to run nginx, not to act as full Linux
distributions.

Standard images:
- Upgrade Ubuntu packages in the builder stage.
- Build a `scratch` runtime containing nginx, required shared libraries, CA
  certificates, passwd/group data, and files needed to serve traffic.
- Do not include Ubuntu package-management metadata or unused utilities such as
  `apt`, `dpkg`, `tar`, `sed`, `libcap2`, `libgcrypt20`, `login`, `passwd`, and
  `util-linux`.

Compat images:
- Use AlmaLinux 8 minimal runtime for older glibc compatibility.
- Run `microdnf update -y` during build.
- Keep the RPM runtime layout for compatibility with the CentOS 7 build target.

If you need extra OS packages or shell-based debugging, build a derived image
from the source Dockerfile or use the compat track.

## Build Performance

Runtime usage is the same Docker experience, but CI build times differ:

- Standard images build quickly on Ubuntu 24.04.
- Compat images build on CentOS 7 with glibc 2.17 compatibility and compile
  OpenSSL 4.0 from source.
- Compat `linux/arm64` builds run through buildx/QEMU, so the compat CI job can
  take around 40 minutes.

This is expected build-time overhead and does not by itself indicate worse nginx
runtime serving performance.

**Not sure which to use?** Try standard first. If you get glibc errors, use compat.

## Release Policy

- `latest` and `latest-compat` are moving tags
- Version tags are better for reproducible testing
- GitHub Releases keep only a small recent history because this project follows mainline, not a stable branch
