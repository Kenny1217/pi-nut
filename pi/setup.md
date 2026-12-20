# Raspberry Pi Setup

## Step 1: Create static ip file
```bash
sudo touch /etc/netplan/99-static-ip.yaml
```

## Step 2: Write to static ip file 
```bash 
sudo vi 99-static-ip.yaml
```
```yaml
---
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dchp4: false
      addresses:
        - 192.168.3.5/24
      routes:
        - to: default
          via: 192.168.3.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

## Step 3: Set file permissions
```bash 
sudo chmod 600 99-static-ip.yaml
```

## Step 4: Test network configuration changes
```bash 
sudo netplan try
```

## Step 5: Apply network configuration changes
```bash 
sudo netplan apply
```
