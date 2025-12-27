# Setup & Installation: Getting NGINX Running

## 1. Concept Overview

### Installation Methods

NGINX can be installed through multiple methods, each with different trade-offs:

**Package Managers (apt, yum, dnf)**:
```
Pros:
  ✓ Simplest installation method
  ✓ Automatic dependency resolution
  ✓ Easy updates (apt upgrade nginx)
  ✓ System integration (systemd)
  ✓ Security updates from distribution
  
Cons:
  ✗ Often outdated versions
  ✗ Limited module selection
  ✗ Cannot customize compile options
  
Best For:
  - Quick setup
  - Standard use cases
  - Production with standard features
```

**Official NGINX Repository**:
```
Pros:
  ✓ Latest stable versions
  ✓ Regular updates
  ✓ Still uses package manager
  ✓ System integration included
  
Cons:
  ✗ Extra setup step (add repository)
  ✗ Limited module selection
  ✗ Cannot customize compile
  
Best For:
  - Production environments
  - Need recent versions
  - Standard feature set
```

**Compile from Source**:
```
Pros:
  ✓ Complete control
  ✓ Custom modules
  ✓ Optimization flags
  ✓ Latest features
  
Cons:
  ✗ Manual dependency management
  ✗ No automatic updates
  ✗ Requires compilation knowledge
  ✗ Manual system integration
  
Best For:
  - Custom requirements
  - Specific module needs
  - Performance optimization
  - Development
```

**Docker Containers**:
```
Pros:
  ✓ Consistent across environments
  ✓ Easy deployment
  ✓ Version isolation
  ✓ No system dependencies
  
Cons:
  ✗ Container overhead
  ✗ More complex setup
  ✗ Network configuration needed
  
Best For:
  - Containerized infrastructure
  - Microservices
  - Development environments
  - Multi-environment deployments
```

### File Structure Overview

**Standard NGINX Installation Layout**:

```
/etc/nginx/                      # Main configuration directory
  ├── nginx.conf                 # Main configuration file
  ├── conf.d/                    # Additional configuration files
  │   └── default.conf
  ├── sites-available/           # Available site configurations (Debian/Ubuntu)
  │   └── default
  ├── sites-enabled/             # Enabled site configurations (symlinks)
  │   └── default -> ../sites-available/default
  ├── snippets/                  # Reusable configuration snippets
  ├── modules-available/         # Available modules
  ├── modules-enabled/           # Enabled modules (symlinks)
  ├── mime.types                 # MIME type definitions
  ├── fastcgi_params             # FastCGI parameters
  ├── proxy_params               # Proxy parameters
  └── ssl/                       # SSL certificates (custom location)

/var/log/nginx/                  # Log files
  ├── access.log                 # Access logs
  └── error.log                  # Error logs

/var/www/                        # Default web root
  └── html/
      └── index.html

/usr/share/nginx/                # NGINX assets
  └── html/                      # Default HTML files

/var/cache/nginx/                # Cache directory
  ├── proxy_cache/
  ├── fastcgi_cache/
  └── uwsgi_cache/

/run/nginx.pid                   # Process ID file
/var/run/nginx.pid               # Alternative PID location
```

### Configuration File Hierarchy

```
Main Configuration (nginx.conf):
  - Global settings
  - Events context
  - HTTP context
  - Include statements

Included Files:
  - conf.d/*.conf (all .conf files)
  - sites-enabled/* (enabled sites)
  - Custom includes

Configuration Inheritance:
  nginx.conf
    └── http { }
          ├── Include conf.d/*.conf
          ├── Include sites-enabled/*
          └── server { }
                └── location { }
```

---

## 2. Core Theory

### Package Installation Process

**Debian/Ubuntu (apt)**:

```bash
# Update package index
apt update

# Install NGINX
apt install nginx

Behind the Scenes:
  1. Download nginx package and dependencies
  2. Extract files to system locations
  3. Create nginx user and group
  4. Set file permissions
  5. Install systemd service file
  6. Enable service (start on boot)
  7. Start nginx service

Installed Components:
  - Binary: /usr/sbin/nginx
  - Config: /etc/nginx/
  - Logs: /var/log/nginx/
  - Web root: /var/www/html/
  - Systemd service: /lib/systemd/system/nginx.service
```

**RHEL/CentOS (yum/dnf)**:

```bash
# Install NGINX
yum install nginx
# or
dnf install nginx

Similar Process:
  1. Resolve dependencies (EPEL repository may be needed)
  2. Install package
  3. Create nginx user
  4. Setup systemd integration
  5. Configure SELinux contexts (if enabled)
  6. Enable and start service

Key Difference:
  - SELinux may require additional configuration
  - Different default paths (some variations)
```

### Official Repository Installation

**Adding NGINX Repository (Ubuntu)**:

```bash
# Install prerequisites
apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring

# Import official NGINX signing key
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

# Set up repository for stable version
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | tee /etc/apt/sources.list.d/nginx.list

# Set repository priority
echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" \
    | tee /etc/apt/preferences.d/99nginx

# Update and install
apt update
apt install nginx

Version Difference:
  Distribution package: Often 1.18.x
  Official repository: Latest stable (1.24.x+)
```

**Adding NGINX Repository (CentOS)**:

```bash
# Create repository file
cat > /etc/yum.repos.d/nginx.repo << 'EOF'
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
EOF

# Install
yum install nginx

Benefits:
  - Latest stable version
  - Regular updates
  - Official support
```

### Systemd Integration

**NGINX Systemd Service**:

```ini
# /lib/systemd/system/nginx.service

[Unit]
Description=The NGINX HTTP and reverse proxy server
After=network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
PIDFile=/run/nginx.pid
ExecStartPre=/usr/sbin/nginx -t
ExecStart=/usr/sbin/nginx
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

**Service Directives Explained**:

```
Type=forking:
  - NGINX master process forks worker processes
  - Service manager tracks master process via PID file

PIDFile=/run/nginx.pid:
  - Location of process ID file
  - Used to track master process

ExecStartPre=/usr/sbin/nginx -t:
  - Run before starting NGINX
  - Tests configuration validity
  - Prevents starting with broken config

ExecStart=/usr/sbin/nginx:
  - Command to start NGINX
  - Master process starts, forks workers

ExecReload=/bin/kill -s HUP $MAINPID:
  - Graceful reload command
  - Sends HUP signal to master
  - Master reloads config, spawns new workers

ExecStop=/bin/kill -s QUIT $MAINPID:
  - Graceful shutdown command
  - Sends QUIT signal
  - Waits for workers to finish requests

PrivateTmp=true:
  - Security feature
  - Private /tmp directory for NGINX
  - Prevents tmp file attacks
```

### User and Permissions

**NGINX User Account**:

```bash
# Created during installation
useradd -r -M -s /sbin/nologin -d /var/cache/nginx nginx

Options explained:
  -r: System account (UID < 1000)
  -M: No home directory created
  -s /sbin/nologin: No shell access (security)
  -d /var/cache/nginx: Home directory for reference

Purpose:
  - NGINX workers run as this user
  - Limited privileges (security)
  - Cannot login to system
```

**File Permissions**:

```bash
# Configuration files
/etc/nginx/
  Owner: root
  Group: root
  Permissions: 755 (rwxr-xr-x)
  
  nginx.conf: 644 (rw-r--r--)
  
Reasoning:
  - Only root can modify configuration
  - Everyone can read (workers need access)
  - Prevents unauthorized config changes

# Web content
/var/www/html/
  Owner: www-data (or nginx)
  Group: www-data
  Permissions: 755
  
  Files: 644
  
Reasoning:
  - NGINX user can read files
  - Serve content to clients
  - Users can't modify without permissions

# Log files
/var/log/nginx/
  Owner: nginx (or www-data)
  Group: adm
  Permissions: 750
  
  Logs: 640
  
Reasoning:
  - NGINX can write logs
  - Admin group can read logs
  - Regular users cannot access
```

### Port Binding

**Privileged Ports (<1024)**:

```
Problem:
  HTTP: Port 80
  HTTPS: Port 443
  Both < 1024 (privileged ports)
  
Linux Restriction:
  Only root can bind to ports < 1024
  Security measure

NGINX Solution:
  1. Master process runs as root
     - Binds to ports 80/443
     - Can bind to privileged ports
     
  2. Worker processes run as nginx user
     - Handle connections
     - Limited privileges
     - Cannot bind to privileged ports
     
  3. Master never handles connections
     - Only management tasks
     - Workers do actual work

Security:
  Master as root: Required for privileged ports
  Workers as nginx: Limited attack surface
  If worker compromised: No root access
```

**Testing Port Binding**:

```bash
# Check what's listening
netstat -tlnp | grep nginx
# or
ss -tlnp | grep nginx

Output:
  tcp   0   0 0.0.0.0:80     0.0.0.0:*   LISTEN   1234/nginx: master
  tcp   0   0 0.0.0.0:443    0.0.0.0:*   LISTEN   1234/nginx: master

Interpretation:
  - Process 1234 (master)
  - Listening on all interfaces (0.0.0.0)
  - Ports 80 and 443
  - TCP protocol
```

---

## 3. Practical Examples

### Example 1: Ubuntu Installation

**Complete Installation Process**:

```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Install NGINX
sudo apt install nginx -y

# Verify installation
nginx -v
# Output: nginx version: nginx/1.18.0 (Ubuntu)

# Check service status
sudo systemctl status nginx
# Output: active (running)

# Test NGINX
curl http://localhost
# Output: Welcome to nginx! HTML page

# Check which port it's listening on
sudo ss -tlnp | grep nginx
# Output: 0.0.0.0:80 ... nginx: master

# View processes
ps aux | grep nginx
# Output:
# root      1234  0.0  0.1  ... nginx: master process /usr/sbin/nginx
# www-data  1235  0.0  0.2  ... nginx: worker process
# www-data  1236  0.0  0.2  ... nginx: worker process

# Test configuration
sudo nginx -t
# Output: 
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# Enable on boot (usually enabled by default)
sudo systemctl enable nginx
# Output: Synchronizing state of nginx.service...

# Check firewall (if ufw enabled)
sudo ufw status
sudo ufw allow 'Nginx Full'  # Allow HTTP and HTTPS
# or
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

### Example 2: CentOS/RHEL Installation

**Installation with SELinux Configuration**:

```bash
# Install NGINX
sudo yum install nginx -y
# or
sudo dnf install nginx -y

# Start and enable service
sudo systemctl start nginx
sudo systemctl enable nginx

# Check SELinux status
getenforce
# Output: Enforcing

# Configure SELinux for NGINX
# Allow NGINX to make network connections (reverse proxy)
sudo setsebool -P httpd_can_network_connect 1

# Allow NGINX to connect to network databases
sudo setsebool -P httpd_can_network_connect_db 1

# If serving files from custom location
sudo semanage fcontext -a -t httpd_sys_content_t "/custom/path(/.*)?"
sudo restorecon -Rv /custom/path

# Configure firewall
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Verify firewall
sudo firewall-cmd --list-all
# Output shows http and https in services

# Test
curl http://localhost
```

### Example 3: Official Repository Installation

**Latest Stable from NGINX.org**:

```bash
# Ubuntu/Debian
# Add repository
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring -y

curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list

# Set priority
echo -e "Package: *\nPin: origin nginx.org\nPin-Priority: 900\n" \
    | sudo tee /etc/apt/preferences.d/99nginx

# Install
sudo apt update
sudo apt install nginx -y

# Verify version (should be latest stable)
nginx -v
# Output: nginx version: nginx/1.24.0

# Check available versions
apt-cache policy nginx

# CentOS/RHEL
# Create repo file
sudo tee /etc/yum.repos.d/nginx.repo << 'EOF'
[nginx-stable]
name=nginx stable repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://nginx.org/keys/nginx_signing.key
module_hotfixes=true
EOF

# Install
sudo yum install nginx -y

# Start and enable
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Example 4: Docker Installation

**Running NGINX in Container**:

```bash
# Pull official image
docker pull nginx:latest

# Run simple container
docker run -d \
  --name my-nginx \
  -p 80:80 \
  nginx:latest

# Test
curl http://localhost

# Run with custom configuration
docker run -d \
  --name my-nginx \
  -p 80:80 \
  -v /path/to/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /path/to/html:/usr/share/nginx/html:ro \
  nginx:latest

# Run with multiple mounts
docker run -d \
  --name my-nginx \
  -p 80:80 \
  -p 443:443 \
  -v /path/to/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v /path/to/conf.d:/etc/nginx/conf.d:ro \
  -v /path/to/html:/usr/share/nginx/html:ro \
  -v /path/to/ssl:/etc/nginx/ssl:ro \
  -v nginx-logs:/var/log/nginx \
  nginx:latest

# View logs
docker logs my-nginx

# Execute commands in container
docker exec my-nginx nginx -t
docker exec my-nginx nginx -s reload

# Stop and remove
docker stop my-nginx
docker rm my-nginx
```

**Docker Compose Configuration**:

```yaml
# docker-compose.yml

version: '3.8'

services:
  nginx:
    image: nginx:latest
    container_name: my-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./html:/usr/share/nginx/html:ro
      - ./ssl:/etc/nginx/ssl:ro
      - nginx-logs:/var/log/nginx
    restart: unless-stopped
    networks:
      - webnet

volumes:
  nginx-logs:

networks:
  webnet:
    driver: bridge
```

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f nginx

# Reload configuration
docker-compose exec nginx nginx -s reload

# Stop services
docker-compose down
```

### Example 5: Compile from Source

**Custom Compilation**:

```bash
# Install dependencies (Ubuntu)
sudo apt install build-essential libpcre3 libpcre3-dev zlib1g zlib1g-dev \
  libssl-dev libgd-dev libgeoip-dev -y

# Download NGINX source
cd /tmp
wget http://nginx.org/download/nginx-1.24.0.tar.gz
tar -xzf nginx-1.24.0.tar.gz
cd nginx-1.24.0

# View available modules
./configure --help | less

# Configure with custom options
./configure \
  --prefix=/etc/nginx \
  --sbin-path=/usr/sbin/nginx \
  --modules-path=/usr/lib/nginx/modules \
  --conf-path=/etc/nginx/nginx.conf \
  --error-log-path=/var/log/nginx/error.log \
  --http-log-path=/var/log/nginx/access.log \
  --pid-path=/var/run/nginx.pid \
  --lock-path=/var/run/nginx.lock \
  --user=nginx \
  --group=nginx \
  --with-http_ssl_module \
  --with-http_v2_module \
  --with-http_realip_module \
  --with-http_gzip_static_module \
  --with-http_stub_status_module \
  --with-stream \
  --with-stream_ssl_module

# Compile
make

# Install
sudo make install

# Create nginx user
sudo useradd -r -M -s /sbin/nologin nginx

# Create systemd service
sudo tee /lib/systemd/system/nginx.service << 'EOF'
[Unit]
Description=The NGINX HTTP and reverse proxy server
After=syslog.target network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid
ExecStartPre=/usr/sbin/nginx -t
ExecStart=/usr/sbin/nginx
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd
sudo systemctl daemon-reload

# Start NGINX
sudo systemctl start nginx
sudo systemctl enable nginx

# Verify
nginx -V
# Shows all compiled modules
```

### Example 6: Initial Configuration

**Basic nginx.conf Setup**:

```nginx
# /etc/nginx/nginx.conf

user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log warn;

events {
    worker_connections 1024;
}

http {
    # Basic settings
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    
    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    
    access_log /var/log/nginx/access.log main;
    
    # Performance
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    
    # Security
    server_tokens off;
    
    # Gzip
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
    
    # Virtual host configs
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

**First Virtual Host**:

```nginx
# /etc/nginx/sites-available/mysite

server {
    listen 80;
    listen [::]:80;
    
    server_name example.com www.example.com;
    
    root /var/www/mysite;
    index index.html index.htm;
    
    access_log /var/log/nginx/mysite_access.log;
    error_log /var/log/nginx/mysite_error.log;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

```bash
# Create web root
sudo mkdir -p /var/www/mysite
sudo chown -R www-data:www-data /var/www/mysite

# Create test page
echo '<h1>Welcome to My Site!</h1>' | sudo tee /var/www/mysite/index.html

# Enable site
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Reload
sudo systemctl reload nginx

# Test
curl -H "Host: example.com" http://localhost
```

---

## 4. Trade-offs & Pitfalls

### Package Manager vs Source

**Distribution Package**:
```
Pros:
  ✓ Easiest installation (one command)
  ✓ Automatic security updates
  ✓ System integration included
  ✓ Tested for distribution
  
Cons:
  ✗ Often outdated (Ubuntu 20.04 has NGINX 1.18 from 2020)
  ✗ Missing modern features
  ✗ Limited module selection
  ✗ Cannot customize build

Example Impact:
  Ubuntu 20.04 default NGINX: 1.18.0 (April 2020)
  Current stable: 1.24.0 (April 2023)
  Missing: 3 years of improvements, security fixes, features
```

**Official Repository**:
```
Pros:
  ✓ Latest stable version
  ✓ Still uses package manager
  ✓ Regular updates
  ✓ Easy to install
  
Cons:
  ✗ Extra setup (add repository)
  ✗ Still limited modules
  ✗ May conflict with system packages

Recommendation: Best middle ground for most users
```

**Source Compilation**:
```
Pros:
  ✓ Complete control
  ✓ Custom modules (geoip2, brotli, etc.)
  ✓ Optimization for specific hardware
  ✓ Latest features immediately
  
Cons:
  ✗ Manual updates required
  ✗ Must recompile for updates
  ✗ No automatic security patches
  ✗ Complex build process
  ✗ Must manage dependencies

When Worth It:
  - Need specific third-party modules
  - Performance-critical applications
  - Custom requirements
  - Willing to manage updates manually
```

### File Location Differences

**Debian/Ubuntu vs RHEL/CentOS**:

```
Configuration Path:
  Both: /etc/nginx/

Sites Management:
  Debian/Ubuntu: 
    - sites-available/
    - sites-enabled/ (symlinks)
  
  RHEL/CentOS:
    - conf.d/ (direct files)

User:
  Debian/Ubuntu: www-data
  RHEL/CentOS: nginx

Web Root:
  Debian/Ubuntu: /var/www/html
  RHEL/CentOS: /usr/share/nginx/html

Pitfall:
  Tutorials often assume Debian layout
  Must adapt for RHEL systems
  Check nginx.conf for actual user and paths
```

### Permission Issues

**Common Permission Problems**:

```
Problem 1: Cannot Read Files

Error Log:
  open() "/var/www/mysite/index.html" failed (13: Permission denied)

Cause:
  NGINX user cannot read file
  
Debugging:
  # Check file permissions
  ls -la /var/www/mysite/index.html
  # Output: -rw------- root root (only root can read!)
  
  # Check NGINX user
  ps aux | grep nginx | grep worker
  # Output: www-data ... nginx: worker
  
Solution:
  # Make readable
  sudo chmod 644 /var/www/mysite/index.html
  sudo chown www-data:www-data /var/www/mysite/index.html

Rule:
  NGINX user must have read access to all served files
  Usually: 644 for files, 755 for directories
```

```
Problem 2: Cannot Write Logs

Error:
  open() "/var/log/nginx/mysite_access.log" failed (13: Permission denied)

Cause:
  Log directory not writable by NGINX user

Solution:
  # Create log directory with correct permissions
  sudo mkdir -p /var/log/nginx
  sudo chown www-data:www-data /var/log/nginx
  sudo chmod 755 /var/log/nginx
```

```
Problem 3: Cannot Create Cache Files

Error:
  mkdir() "/var/cache/nginx/proxy_cache" failed (13: Permission denied)

Solution:
  sudo mkdir -p /var/cache/nginx/proxy_cache
  sudo chown -R www-data:www-data /var/cache/nginx
  sudo chmod -R 755 /var/cache/nginx
```

### Port Conflicts

**Port Already in Use**:

```
Error:
  bind() to 0.0.0.0:80 failed (98: Address already in use)

Cause:
  Another service using port 80

Debugging:
  # Find what's using port 80
  sudo netstat -tlnp | grep :80
  # or
  sudo ss -tlnp | grep :80
  
  # Output might show:
  tcp  0  0  0.0.0.0:80  0.0.0.0:*  LISTEN  1234/apache2

Solutions:

1. Stop conflicting service:
   sudo systemctl stop apache2
   sudo systemctl disable apache2

2. Use different port for NGINX:
   listen 8080;
   # Then access via http://localhost:8080

3. Use different IP:
   listen 192.168.1.10:80;
   # Only bind to specific IP
```

### SELinux Issues (RHEL/CentOS)

**Common SELinux Problems**:

```
Problem: Cannot Connect to Backend

Error Log:
  connect() to 127.0.0.1:3000 failed (13: Permission denied)

Cause:
  SELinux blocking network connections

Check:
  sudo getsebool httpd_can_network_connect
  # Output: httpd_can_network_connect --> off

Solution:
  sudo setsebool -P httpd_can_network_connect on
```

```
Problem: Cannot Read Files

Error Log:
  open() "/custom/path/index.html" failed (13: Permission denied)

Cause:
  SELinux context incorrect

Check:
  ls -Z /custom/path/index.html
  # Output: -rw-r--r--. root root unconfined_u:object_r:user_home_t:s0

Solution:
  # Set correct context
  sudo semanage fcontext -a -t httpd_sys_content_t "/custom/path(/.*)?"
  sudo restorecon -Rv /custom/path
  
  # Verify
  ls -Z /custom/path/index.html
  # Output: ... httpd_sys_content_t ...
```

### Firewall Configuration

**Forgotten Firewall Rules**:

```
Symptom:
  NGINX running
  Localhost works: curl http://localhost ✓
  External access fails: curl http://server-ip ✗

Cause:
  Firewall blocking ports 80/443

Ubuntu (ufw):
  # Check status
  sudo ufw status
  
  # Allow NGINX
  sudo ufw allow 'Nginx Full'
  # or specific ports
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp

RHEL/CentOS (firewalld):
  # Check status
  sudo firewall-cmd --list-all
  
  # Allow services
  sudo firewall-cmd --permanent --add-service=http
  sudo firewall-cmd --permanent --add-service=https
  sudo firewall-cmd --reload
```

---

## 5. Mental Models

### The Building Construction Analogy

**NGINX Installation = Building a House**

```
Foundation (Base Installation):
  Package Manager: Pre-fab house
    - Quick assembly
    - Standard design
    - Limited customization
    - Guaranteed quality
    
  From Source: Custom build
    - Choose every detail
    - Longer construction
    - Requires expertise
    - Complete control

Structure (Configuration):
  nginx.conf: Blueprint
    - Defines overall structure
    - Sets global rules
    - References other plans
    
  Sites: Individual rooms
    - Each with specific purpose
    - Can be added/removed
    - Independent configuration

Utilities (Services):
  Systemd: Building management system
    - Automatic startup
    - Health monitoring
    - Maintenance scheduling
    
  Logs: Security cameras
    - Record all activity
    - Review for issues
    - Archive history

Permissions (Security):
  User/Group: Access control
    - NGINX user: Building staff
    - Root: Building owner
    - Limited access for security
```

### The Restaurant Franchise Analogy

**Installation Methods = Restaurant Setup**

```
Distribution Package: Franchise Package
  - Standard equipment included
  - Proven recipes (configuration)
  - Training provided (documentation)
  - Support network (community)
  - Limited menu customization
  
  Best for: Quick opening, standard operation

Official Repository: Premium Franchise
  - Upgraded equipment
  - Latest recipes
  - Still franchise support
  - More flexibility
  
  Best for: Quality with convenience

From Source: Independent Restaurant
  - Choose all equipment
  - Create custom menu
  - No franchise restrictions
  - Must manage everything yourself
  
  Best for: Unique vision, specific needs

Docker: Food Truck
  - Mobile setup
  - Consistent anywhere
  - Quick deployment
  - Limited space
  
  Best for: Multiple locations, temporary setups
```

---

## 6. Key Takeaways

### Installation Decision Matrix

```
Choose Distribution Package When:
  ☑ Quick setup needed
  ☑ Standard features sufficient
  ☑ Automatic updates desired
  ☑ Limited NGINX experience
  ☑ Production with standard requirements

Choose Official Repository When:
  ☑ Need recent version
  ☑ Standard features sufficient
  ☑ Want automatic updates
  ☑ Production environment
  ☑ Balance of features and ease

Choose Source Compilation When:
  ☑ Need specific modules
  ☑ Custom requirements
  ☑ Performance optimization needed
  ☑ Development/testing
  ☑ Willing to manage updates

Choose Docker When:
  ☑ Containerized infrastructure
  ☑ Multiple environments
  ☑ Microservices architecture
  ☑ Consistent deployment needed
  ☑ Development environments
```

### Essential Commands

```bash
# Installation
apt install nginx          # Debian/Ubuntu
yum install nginx          # RHEL/CentOS
docker pull nginx          # Docker

# Service Management
systemctl start nginx      # Start service
systemctl stop nginx       # Stop service
systemctl restart nginx    # Restart service
systemctl reload nginx     # Reload config
systemctl status nginx     # Check status
systemctl enable nginx     # Enable on boot

# Configuration
nginx -t                   # Test configuration
nginx -T                   # Test and dump config
nginx -s reload            # Reload configuration
nginx -s stop              # Stop NGINX
nginx -V                   # Show version and compile options

# Debugging
systemctl status nginx     # Service status
journalctl -u nginx        # View service logs
tail -f /var/log/nginx/error.log   # Watch error log
ps aux | grep nginx        # Show processes
ss -tlnp | grep nginx      # Show listening ports
```

### Post-Installation Checklist

```
☑ NGINX installed and running
☑ Service enabled on boot
☑ Firewall configured (ports 80, 443 allowed)
☑ SELinux configured (if applicable)
☑ User and permissions correct
☑ Configuration tested (nginx -t)
☑ Logs accessible and rotating
☑ Default page accessible
☑ Systemd service working
☑ Documentation reviewed
```

### Common Mistakes

```
❌ Not testing configuration before reload
   ✓ Always run: nginx -t

❌ Wrong file permissions
   ✓ NGINX user must read files: 644
   ✓ Directories executable: 755

❌ Forgetting firewall configuration
   ✓ Open ports 80 and 443

❌ Not enabling service on boot
   ✓ Run: systemctl enable nginx

❌ Ignoring SELinux on RHEL/CentOS
   ✓ Configure SELinux booleans

❌ Using outdated distribution package
   ✓ Consider official repository

❌ Not checking logs after installation
   ✓ Review: /var/log/nginx/error.log

❌ Leaving default configuration in production
   ✓ Customize for your needs

❌ No backup before changes
   ✓ Backup: /etc/nginx/ directory

❌ Not documenting custom installation
   ✓ Document: Compile options, modules
```

### Security Hardening After Installation

```bash
# Disable server tokens
# In nginx.conf http block:
server_tokens off;

# Limit request size
client_max_body_size 10m;

# Set timeouts
client_body_timeout 12;
client_header_timeout 12;

# Hide NGINX version in errors
server_tokens off;

# Run as non-root user (already default)
# Verify:
ps aux | grep nginx
# Should show: www-data or nginx for workers

# Restrict access to configuration
sudo chmod 644 /etc/nginx/nginx.conf
sudo chown root:root /etc/nginx/nginx.conf

# Set up log rotation
# Usually configured by default in:
/etc/logrotate.d/nginx

# Update regularly
sudo apt update && sudo apt upgrade nginx
```

### Troubleshooting Guide

```
Issue: Service won't start
  1. Check logs: journalctl -u nginx
  2. Test config: nginx -t
  3. Check port conflicts: ss -tlnp | grep :80
  4. Verify permissions: ls -l /etc/nginx/

Issue: Cannot access from external
  1. Check firewall: ufw status / firewall-cmd --list-all
  2. Verify NGINX listening: ss -tlnp | grep nginx
  3. Test locally: curl http://localhost
  4. Check network: ping server-ip

Issue: Permission denied errors
  1. Check NGINX user: ps aux | grep nginx
  2. Check file ownership: ls -l /path/to/file
  3. Check SELinux: getenforce / ls -Z
  4. Fix permissions: chown www-data:www-data

Issue: Configuration reload fails
  1. Test first: nginx -t
  2. Check syntax errors in config
  3. Verify file paths exist
  4. Check for typos

Issue: Docker container exits immediately
  1. Check logs: docker logs container-name
  2. Verify configuration mounted correctly
  3. Check file permissions
  4. Test config: docker exec container nginx -t
```

**Proper installation and initial configuration set the foundation for a secure, performant NGINX deployment. Understanding your installation method's trade-offs and following best practices ensures a smooth operational experience.**
