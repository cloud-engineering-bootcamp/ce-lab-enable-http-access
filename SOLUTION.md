# Lab M2.04 - Enable HTTP Access and Configure Web Server

## Learning Objectives Achieved
- Configured security groups to allow HTTP traffic
- Set up Nginx as a reverse proxy
- Deployed a simple Node.js application
- Configured Nginx to proxy requests to the backend application
- Tested traffic flow from the internet to the application

## Architecture Overview
- **EC2 Instance**: `ip-172-31-39-117.eu-central-1.compute.internal`
- **Web Server**: Nginx (listening on port 80)
- **Application**: Node.js Express app (running on port 8080)
- **Security Group**: `week2-web-server-sg` (`sg-0b5612f88646bc81c`)

## Step-by-Step Process

### 1. Security Group Configuration
I updated the security group `week2-web-server-sg` to allow inbound HTTP traffic:

- **Security Group ID**: `sg-0b5612f88646bc81c`
- **Inbound Rules Added**:
  - SSH (port 22) - TCP - from my IP (for management)
  - HTTP (port 80) - TCP - from `0.0.0.0/0`

![Security group inbound rules showing HTTP (port 80) and SSH (port 22) allowed, confirming the instance can receive web traffic from the internet.](screenshots/01-security-group-http-rule.png)

### 2. Application Setup
I created a simple Node.js Express application:

```bash
mkdir ~/app && cd ~/app
npm init -y
npm install express
```

Created `index.js` with a basic route returning a success message.
The application runs on port 8080.

![Terminal output showing the Node.js application process running, confirming the backend service is active.](screenshots/03-services-running.png)

### 3. Nginx Installation and Configuration
Installed Nginx:

```bash
sudo yum install -y nginx
```

Configured Nginx as a reverse proxy by creating `/etc/nginx/conf.d/app.conf`:

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://localhost:8080;
    }
}
```

Started and verified the Nginx service:

```bash
sudo systemctl start nginx
sudo systemctl status nginx
```

![Terminal output showing Nginx master and worker processes running, confirming the web server is active.](screenshots/03-services-running.png)

![Terminal output showing a successful local curl test to the application and proxy, confirming requests are being forwarded correctly.](screenshots/04-curl-test.png)

### 4. Testing
Local test:

```bash
curl http://localhost:8080
curl http://$(curl -s ifconfig.me)
```

Public test:
Accessed the application via browser using the public IP: `3.79.1.120`

Result:

> Hello from ip-172-31-39-117.eu-central-1.compute.internal!
> You've successfully configured HTTP access

![Browser view showing the application successfully loaded through the public IP address, confirming internet access works end to end.](screenshots/02-browser-working-webpage.png)

## Public URL
- **Public IP**: `3.79.1.120`
- **Test URL**: [http://3.79.1.120](http://3.79.1.120)

## Files Included in Submission
- `configs/app.conf`

```nginx
server {
    listen 80;
    location / {
        proxy_pass http://localhost:8080;
    }
}
```

- `application/index.js`
- `application/package.json`

## Reflection
### Why use Nginx as a reverse proxy?
Using Nginx as a reverse proxy provides several important benefits:
- Security: Hides the internal application port (8080) from the internet
- Performance: Nginx is highly efficient at handling concurrent connections and serving static content
- Load Balancing: Easy to scale by adding more backend application instances later
- SSL Termination: Central point to handle HTTPS (future enhancement)
- Request Routing: Can route different paths to different services
- Logging and Monitoring: Centralized access logs and easier monitoring

This setup follows industry best practices for exposing web applications securely and efficiently.

## Troubleshooting Notes
- Ensured the security group allowed port 80 from anywhere
- Verified Nginx was properly proxying to port 8080
- Confirmed the Node.js app was running in the background
- Used `lsof` and `ps aux` to verify services were listening correctly

