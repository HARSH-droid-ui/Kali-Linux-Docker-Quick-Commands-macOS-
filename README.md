## Kali Linux Docker – Quick Commands (macOS)

### 1. List running containers

```bash
docker ps
```

### 2. List all containers (running + stopped)

```bash
docker ps -a
```

### 3. Pull Kali Linux image (first time only)

```bash
docker pull kalilinux/kali-rolling
```

### 4. Create a Kali container

```bash
docker run -it --name kali kalilinux/kali-rolling
```

### 5. Start an existing Kali container

```bash
docker start kali
```

### 6. Start and attach to the Kali terminal (Recommended)

```bash
docker start -ai kali
```

### 7. Enter a running Kali container from macOS Terminal

```bash
docker exec -it kali bash
```

### 8. Exit Kali

```bash
exit
```

### 9. Stop Kali

```bash
docker stop kali
```

### 10. Restart Kali

```bash
docker restart kali
```

### 11. Remove the Kali container

```bash
docker rm kali
```

### 12. Remove the Kali image

```bash
docker rmi kalilinux/kali-rolling
```

---

## Install packages inside Kali

Update:

```bash
apt update
```

Upgrade:

```bash
apt full-upgrade -y
```

Install a package:

```bash
apt install <package-name>
```

Example:

```bash
apt install nmap
```

---

## Daily Workflow

```bash
# Start Kali
docker start -ai kali

# Update packages
apt update

# Install tools
apt install nmap

# Exit
exit

# Stop container
docker stop kali
```

### ⭐ Most Used Commands

```bash
docker start -ai kali
docker exec -it kali bash
docker ps
docker ps -a
docker stop kali
exit
```

These commands are enough for day-to-day use of your Kali Linux Docker container on macOS.
