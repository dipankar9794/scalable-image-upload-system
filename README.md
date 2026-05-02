# Scalable Image Upload Server (NGINX + AWS S3)

## Setup Steps

This project is a backend system where images are uploaded to AWS S3 using a Node.js server. The system uses multiple backend instances and NGINX as a load balancer.

To set up the project:

First install dependencies using:
npm install

Then start two backend servers in separate terminals:

$env:PORT=3001; node server.js  
$env:PORT=3002; node server.js  

After that, start NGINX by running:
start nginx.exe

Once everything is running, the system is ready for testing.

---

## How to Run Multiple Instances

Two backend servers are used in this project:

- Server 1 runs on port 3001  
- Server 2 runs on port 3002  

NGINX distributes incoming requests between these two servers using a round-robin load balancing method. This means each request is sent alternately to different servers to balance the load.

---

## NGINX Configuration

NGINX is configured as a reverse proxy and load balancer. It listens on port 80 and forwards requests to backend servers.

Configuration:

worker_processes 1;

events {
    worker_connections 1024;
}

http {

    include mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    upstream backend_servers {
        server 127.0.0.1:3001;
        server 127.0.0.1:3002;
    }

    server {
        listen 80;
        server_name localhost;

        location / {
            proxy_pass http://backend_servers;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}

---

## Sample Request/Response

### Request
curl.exe -X POST http://localhost/upload -F "image=@image.jpg"

### Response
{
  "url": "https://your-bucket-name.s3.amazonaws.com/unique-image.jpg"
}

---

## Project Summary

This system uploads images to AWS S3 using a Node.js backend. NGINX acts as a load balancer to distribute requests between multiple backend servers. This helps simulate a scalable architecture where traffic is handled efficiently without overloading a single server.

The project demonstrates:
- Backend API development
- AWS S3 integration
- Load balancing using NGINX
- Running multiple server instances
