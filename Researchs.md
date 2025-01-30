# SSL Configuration Report for the Backend

## Introduction

To ensure secure communication between backend services and clients, it is essential to configure SSL (Secure Sockets Layer). This document outlines the necessary steps to implement SSL in backend services in a .NET environment.

## Steps for SSL Configuration

### Identify the Web Server

Before proceeding with SSL configuration, determine which web server the backend is using:

- **Kestrel** (built-in server in ASP.NET Core)
- **IIS** (Internet Information Services)
- **Nginx or Apache** (acting as a reverse proxy for .NET applications)

### Obtain an SSL Certificate

There are several ways to obtain an SSL certificate:

- **Self-signed certificate** (for development and local testing)
- **Let's Encrypt** (free and automated SSL certificate for production)
- **Paid SSL certificates** (from a Certificate Authority like DigiCert, GoDaddy, etc.)

### Generate a Self-Signed Certificate (For Local Development)

To generate a self-signed certificate for a local development environment, run the following command using OpenSSL:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

Convierte los archivos .pem a .pfx:

```bash
openssl pkcs12 -export -out certificate.pfx -inkey key.pem -in cert.pem
```

## Configure SSL in .NET

### Using Kestrel (ASP.NET Core)

Modify the appsettings.json file to configure the Kestrel server:

```json
"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://localhost:5001",
      "Certificate": {
        "Path": "path/to/certificate.pfx",
        "Password": "your_password"
      }
    }
  }
}
```
Then, update Program.cs:

```bash
var builder = WebApplication.CreateBuilder(args);
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.UseHttps("path/to/certificate.pfx", "your_password");
    });
});
var app = builder.Build();
app.Run();
```

### Using IIS

- Open IIS Manager
- Select your site and click on Bindings
- Add a new binding for https and select your SSL certificate
- Ensure that the site is accessible via https://yourdomain.com

## Forcing the Use of HTTPS

- Redirect HTTP to HTTPS using middleware:

```bash
app.UseHttpsRedirection();
```
- Use HSTS (HTTP Strict Transport Security):
```bash
app.UseHsts();
```

## Testing and Validation

- Use the SSL Labs Test (SSL Labs) to verify the SSL configuration.
- Check for certificate expiration and automate its renewal (e.g., using Certbot for Let's Encrypt).
- Monitor logs for security warnings and errors.

## Conclusion

Following these steps ensures secure communication between backend services and clients. Proper SSL configuration in .NET helps prevent security breaches and ensures compliance with best security practices.


# Frontend

## Modify angular.json to Set baseHref

```bash
"options": {
    "outputPath": "dist/eras-fe",
    "index": "src/index.html",
    "baseHref": "/"
}
```
## Check the environments resources must be with https

```json
"options": {
    "outputPath": "dist/eras-fe",
    "index": "src/index.html",
    "baseHref": "/"
}
```

## Create new Dockerfile in ERAS-FE

```bash
FROM nginx:alpine

COPY ssl/nginx.crt /etc/nginx/ssl/nginx.crt
COPY ssl/nginx.key /etc/nginx/ssl/nginx.key

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist/eras-fe /usr/share/nginx/html

# Expose ports
EXPOSE 80
EXPOSE 443
```
## Add new service in docker-compose.yml

```bash
nginx:
    build:
      context: ./ERAS-FE
      dockerfile: Dockerfile.nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ssl_certs:/etc/nginx/ssl
    depends_on:
      - frontend
      - backend
    networks:
      - eras_network
```

## Create a nginx.conf in root path of FE
```bash
server {
    listen 80;
    listen [::]:80;
    server_name localhost;
    return 301 https://$host$request_uri;
}
```
```bash
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    
    ssl_certificate /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
    
    root /usr/share/nginx/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

# EC2
## Install openssl in the VM
```bash
sudo apt openssl
```
## Generate certificade
- Create a ssl certificade using openssl

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout selfsigned.key -out selfsigned.crt
```

- Move the files.

```bash
sudo mkdir -p /etc/nginx/ssl
sudo mv selfsigned.* /etc/nginx/ssl/
```
