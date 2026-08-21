# self-hosting-mobile
# Hosting Servers on Android Using Termux + Cloudflare Tunnel

A complete guide to hosting web servers on your Android phone with persistent URLs using Cloudflare Tunnel.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Cloudflare Tunnel Setup](#cloudflare-tunnel-setup)
4. [Running Services with PM2](#running-services-with-pm2)
5. [Keeping Services Alive 24/7](#keeping-services-alive-247)
6. [Troubleshooting](#troubleshooting)

## Prerequisites

- Android phone (Android 7+ recommended)
- Custom domain (managed by Cloudflare)
- Laptop/PC for initial setup
- WiFi connection

## Initial Setup

### 1. Install Termux
Download from [F-Droid](https://f-droid.org/en/packages/com.termux/) (not Google Play)

### 2. Install Required Packages
```bash
pkg update && pkg upgrade
pkg install openssh
pkg install cloudflared
pkg install nodejs-lts
pkg install npm
pkg install proot
pkg install termux-api
```

### 3. Enable SSH Access
```bash
# Set password
passwd

# Start SSH daemon
sshd

# Check your IP
ip addr show wlan0

# Get user Id
whoami
```



### 4. Connect from Laptop
```powershell
# From laptop (PowerShell)
ssh -p 8022 u0_a123@<phone-ip>
```

## Cloudflare Tunnel Setup

### 1. Create Tunnel on Laptop
```powershell
# Install cloudflared on laptop
winget install cloudflare.cloudflared

# Login to Cloudflare
cloudflared tunnel login

# Create tunnel
cloudflared tunnel create my-tunnel

# Note the tunnel ID (UUID)
```

### 2. Route Domain to Tunnel
```powershell
# Route your domain
cloudflared tunnel route dns my-tunnel yourdomain.com
```

### 3. Transfer Files to Phone
```powershell
# Copy credentials to phone
scp -P 8022 ~/.cloudflared/<TUNNEL_ID>.json u0_a663@<phone-ip>:/data/data/com.termux/files/home/.cloudflared/
scp -P 8022 ~/.cloudflared/cert.pem u0_a663@<phone-ip>:/data/data/com.termux/files/home/.cloudflared/
```

### 4. Configure Tunnel 
```bash
# Create config file
cat > ~/.cloudflared/config.yml << 'EOF'
tunnel: <TUNNEL_ID>
credentials-file: /data/data/com.termux/files/home/.cloudflared/<TUNNEL_ID>.json

ingress:
  - hostname: yourdomain.com
    service: http://localhost:8000
  - service: http_status:404
EOF
```

### 5. Fix DNS Resolution in Termux
```bash
# Create resolv.conf
mkdir -p $PREFIX/etc
echo "nameserver 1.1.1.1" > $PREFIX/etc/resolv.conf
echo "nameserver 8.8.8.8" >> $PREFIX/etc/resolv.conf
```

### 6. Create Tunnel Runner Script
```bash
cat > ~/tunnel-run.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
proot -b $PREFIX/etc/resolv.conf:/etc/resolv.conf cloudflared tunnel --config /data/data/com.termux/files/home/.cloudflared/config.yml run
EOF

chmod +x ~/tunnel-run.sh
```

### 7. Test Tunnel
```bash
# Run tunnel directly
~/tunnel-run.sh
```

Should see "Registered tunnel connection" messages.

## Running Services with PM2

### 1. Install PM2
```bash
npm install -g pm2
```

### 2. Create Ecosystem Config
```bash
cat > ~/ecosystem.config.js << 'EOF'
module.exports = {
  apps: [
    {
      name: 'your-app',
      cwd: '/path/to/your/app',
      script: 'build/index.js',
      node_args: '--max-old-space-size=128',
      max_memory_restart: '150M',
      env: {
        NODE_ENV: 'production'
      }
    }
    // Add more apps as needed
  ]
};
EOF
```

### 3. Start Services
```bash
pm2 start ~/ecosystem.config.js
pm2 save
```

## Keeping Services Alive 24/7

### 1. Wake Lock
```bash
termux-wake-lock
```

### 2. Create Startup Scripts

**Services Starter:**
```bash
cat > ~/start-services.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
termux-wake-lock
pm2 resurrect
echo "Services started!"
EOF
chmod +x ~/start-services.sh
```

**Tunnel Starter:**
```bash
cat > ~/start-tunnel.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
pm2 delete cloudflared-tunnel 2>/dev/null
pm2 start ~/tunnel-run.sh --name "cloudflared-tunnel"
pm2 save
echo "Tunnel started!"
EOF
chmod +x ~/start-tunnel.sh
```

### 3. Auto-Start on Boot
Install **Termux:Boot** from F-Droid, then:
```bash
mkdir -p ~/.termux/boot/
cat > ~/.termux/boot/auto-start.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash
sleep 10
termux-wake-lock
~/start-services.sh
~/start-tunnel.sh
EOF
chmod +x ~/.termux/boot/auto-start.sh
```

### 4. Android Settings for 24/7 Operation
- **Settings → Battery → Battery optimization** → Exclude Termux
- **Settings → Apps → Termux → Battery** → Unrestricted
- Keep phone plugged in
- Disable battery saver

## Troubleshooting

### DNS Issues
**Symptom:** `lookup ... on [::1]:53: read udp: connection refused`

**Fix:**
```bash
mkdir -p $PREFIX/etc
echo "nameserver 1.1.1.1" > $PREFIX/etc/resolv.conf
echo "nameserver 8.8.8.8" >> $PREFIX/etc/resolv.conf
```

### .env Not Loading
**Symptom:** Services show `undefined` for PORT

**Fix:** Start services from their directory:
```bash
cd /path/to/service
pm2 start npm --name "service-name" -- start
```

### SSH Connection Refused
**Symptom:** `ssh: connect to host ... Connection refused`

**Fix:**
```bash
# Start sshd
sshd

# Check IP
ifconfig wlan0

# Use correct port (8022 for Termux)
ssh -p 8022 u0_a663@<phone-ip>
```

### Tunnel Shows 504 Error
**Symptom:** Browser shows 504 Gateway Timeout

**Fix:**
```bash
# Check if your service is running
curl http://localhost:8000

# Check if port is listening
netstat -tulpn | grep 8000

# Restart service
pm2 restart your-app
```

### Phone IP Changed
**Symptom:** SSH works before but not now

**Fix:** Set static IP:
1. Settings → WiFi → Long press network
2. Modify network → Advanced
3. IP settings → Static
4. Set IP (e.g., 192.168.1.100)

## Useful Commands

### View IP
```bash
~/show-ip.sh
```

### Check Services
```bash
pm2 status
```

### View Logs
```bash
pm2 logs
```

### Monitor Resources
```bash
pm2 monit
```

### Check Tunnel
```bash
pm2 logs cloudflared-tunnel
```

### Restart Everything
```bash
pm2 restart all
~/start-tunnel.sh
```

## File Structure

```
~/
├── .cloudflared/
│   ├── config.yml
│   ├── cert.pem
│   └── <TUNNEL_ID>.json
├── ecosystem.config.js
├── tunnel-run.sh
├── start-services.sh
├── start-tunnel.sh
├── show-ip.sh
└── .termux/
    └── boot/
        └── auto-start.sh
```

## Important Notes

- Termux uses port 8022 for SSH (not 22)
- Phone must stay on and connected to WiFi
- Use wake lock to prevent sleep
- Memory limits are crucial for phone hosting
- Monitor RAM usage with `free -h`
- Clear logs periodically: `pm2 flush`

## Quick Start After Phone Reboot

1. Open Termux
2. Run `~/start-services.sh`
3. Run `~/start-tunnel.sh`
4. Check `pm2 status`

## Security Tips

- Change SSH password regularly
- Use strong passwords
- Keep packages updated: `pkg update && pkg upgrade`
- Don't expose unnecessary ports
- Use Cloudflare Access for additional security

---

**Happy Hosting! 🚀**
