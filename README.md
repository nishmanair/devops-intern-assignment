# AWS DevOps Deployment Project

## Objective
Deploy a simple website on an AWS EC2 instance using an Nginx web server.

## EC2 Instance Details
- **OS:** Ubuntu Server
- **Public IP:** 13.235.27.81

## Setup & Installation Steps

### 1. Connecting via SSH
```bash
chmod 400 devops-key.pem
ssh -i "devops-key.pem" ubuntu@13.235.27.81

2. System Update & Nginx Installation
sudo apt update
sudo apt install nginx -y

3. Linux Diagnostics Commands Used
df -h (Disk usage)

free -m (Memory usage)

top -b -n 1 | head -n 20 (Running processes)

4. Deploying Webpage
Overwrote the default file located at /var/www/html/index.html with custom user profile elements and restarted the web service using:

sudo systemctl restart nginx

### Step 3: Save and Exit
1. Press **`Ctrl + O`** on your keyboard.
2. Press **`Enter`** to accept the file name.
3. Press **`Ctrl + X`** to close the editor.

---

### Step 4: Link and Push to GitHub
Now that your `README.md` file is safely saved, let's stage your files and send them to GitHub. Run these commands one by one in your terminal:

```bash
git add index.html README.md

git commit -m "Initial commit with deployment files"
