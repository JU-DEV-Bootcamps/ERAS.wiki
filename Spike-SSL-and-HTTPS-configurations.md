# EC2

## Install openssl in the VM
```bash
sudo apt openssl
```
## Generate CA Key & Certificate
- Create a ssl certificade using openssl

```bash
openssl req -x509 -sha256 -days 365 -newkey rsa:4096 -keyout rootCA.key -out rootCA.crt -config san.cnf
```
## Create Config File (`san.cnf`) (optional)
```cnf
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no

[req_distinguished_name]
C = US
ST = California
L = San Francisco
O = My Company
CN = mydomain.com  # MUST match your domain

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = mydomain.com    # Domain name
IP.1 = 192.168.1.100    # Server IP
```
## Generate SSL Certificate
```bash
# Create private key
openssl genrsa -out domain.key 2048
# Create CSR
openssl req -new -key domain.key -out domain.csr -config san.cnf
# Sign with CA
openssl x509 -req -CA rootCA.crt -CAkey rootCA.key -in eras.csr -out eras.crt -days 365 -CAcreateserial -extensions v3_req -extfile san.cnf
```
## Convert From PEM to DER
```bash
openssl x509 -in eras.crt -outform der -out eras.der
```

## Convert From PEM to PKCS12
```bash
openssl pkcs12 -inkey eras.key -in eras.crt -export -out eras-backend.pfx
```
## Give permission to the certificates
```bash
chmod 644 eras.key
chmod 644 eras.crt
chmod 644 eras-backend.pfx
```
## Create a nginx.conf in a EC2's folder
```bash
server {
    listen 80;
    listen [::]:80;
    server_name localhost;
    return 301 https://$host$request_uri;
}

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




# Frontend

## Modify angular.json to Set baseHref

```bash
"options": {
    "outputPath": "dist/eras-fe",
    "index": "src/index.html",
    "baseHref": "/" // Add this line
}
```
## Check the environments resources must be with https

```typescript
export const environment = {
  production: false,
  apiUrl: 'your-api-url', //must be with https
  clientId: 'your-client-id-from-google-oauth',
  keycloak: {
    url: 'keycloak.server', ////must be with https
    realm: 'ERAS-realm',
    clientId: 'public-client'
  }
};

```

## Create new Dockerfile in ERAS-FE

```bash
FROM nginx:alpine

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
      - /etc/ssl/certs/domain.crt:/etc/nginx/ssl/nginx.crt:ro
      - /etc/ssl/certs/domain.key:/etc/nginx/ssl/nginx.key:ro
      - /etc/nginx/conf.d/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - frontend
      - backend
    networks:
      - eras_network
```


# SSL Configuration Report for the Backend

## Introduction

To enable HTTPS in your container, we need to generate an SSL/TLS certificate. In this case, we'll generate a self-signed certificate for development environments.

### Step 1: Generate Development Certificates
To enable HTTPS in your container, we need to generate an SSL/TLS certificate. In this case, we'll generate a self-signed certificate for development environments.

1- Open the terminal and run the following commands:

```bash
dotnet dev-certs https -ep ${HOME}/.aspnet/https/aspnetapp.pfx -p $CREDENTIAL_PLACEHOLDER$
dotnet dev-certs https --trust
```

- **$CREDENTIAL_PLACEHOLDER$**: Replace this with a password for the certificate.
- The first command generates the .pfx certificate file in the ~/.aspnet/https directory.
- The second command trusts the generated certificate on your local machine.

### Step 2: Create a docker-compose.debug.yml File

For Docker Compose to recognize and use the generated certificate, you need to create a docker-compose.yml file in the root of your project.

1- Create the docker-compose.yml file with the following content:

```yaml
version: '3.4'

services:
  webapp:
    image: mcr.microsoft.com/dotnet/samples:aspnetapp
    ports:
      - "80:80"
      - "443:443"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ASPNETCORE_URLS=https://+:443;http://+:80
      - KESTREL_CERTIFICATE_PASSWORD=password
      - KESTREL_CERTIFICATE_PATH=/https/aspnetapp.pfx
    volumes:
      - ~/.aspnet/https:/https:ro
```

- **ASPNETCORE_Kestrel__Certificates__Default__Password=password: Replace this with the password you used to generate the certificate.**
- **ASPNETCORE_Kestrel__Certificates__Default__Path=/https/aspnetapp.pfx: Specifies the location of the certificate file inside the container.**
- **[Let's Encrypt](volumes: Maps the ~/.aspnet/https directory (where the certificate is stored) to /https inside the container, allowing the container to access the .pfx file.)**

### Step 3 Using Kestrel (ASP.NET Core)

Modify the appsettings.json file to configure the Kestrel server:

```json
"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://localhost:5001",
      "Certificate": {
        "Path": "%KESTREL_CERTIFICATE_PATH%",
        "Password": "%KESTREL_CERTIFICATE_PASSWORD%"
      }
    }
  }
}
```
Then, update Program.cs:

```bash
var builder = WebApplication.CreateBuilder(args);

var certPath = Environment.GetEnvironmentVariable("KESTREL_CERTIFICATE_PATH");
var certPassword = Environment.GetEnvironmentVariable("KESTREL_CERTIFICATE_PASSWORD");

builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        if (!string.IsNullOrEmpty(certPath) && !string.IsNullOrEmpty(certPassword))
        {
            listenOptions.UseHttps(certPath, certPassword);
        }
        else
        {
 
        }
    });
});

var app = builder.Build();
app.Run();
```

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


# Guide for Setting Up Keycloak in Docker with SSL TLS Certificates from Let's Encrypt

## 1. Background and Scope

This article presents a detailed and tested guide for deploying a Keycloak server using Docker and SSL/TLS certificates generated by Let's Encrypt. The instructions are based on reliable sources and have been validated to ensure a successful process.

The guide was originally written in 2021 and updated in 2023. It is designed to streamline the configuration process and facilitate the creation of environments for demos, proofs of concept, or tests in production.

---

## 2. Prerequisites

Before you begin, make sure you meet the following prerequisites:

- **Operating System**: Ubuntu 20.04 or later.
- **DNS**: Ensure you have a Fully Qualified Domain Name (FQDN) that is resolvable.
- **Firewall Rules**: Ensure the following ports are open:
  - 22 (SSH)
  - 443 (SSL/TLS)
  - 80 (HTTP)
- **SSL/TLS Certificates with Let's Encrypt**: To generate the certificates.

---

## 3. Generating SSL/TLS Certificates with Let's Encrypt

1. **SSH to the Keycloak server**:
   Connect to the Keycloak server.

2. **Install Certbot**:
   Run the following commands to install Certbot, the official Let's Encrypt tool.

   ```bash
   sudo snap install --classic certbot
   sudo ln -s /snap/bin/certbot /usr/bin/certbot
   ```
3. **Generate the Certificate**:
   Run the following command to generate the SSL/TLS certificates.

   ```bash
   sudo certbot certonly --standalone
   ```
   When finished, you will have the fullchain.pem (certificate) and privkey.pem (private key) files.

---

## 4. Installing and Configuring Docker

1. **Configure the Docker repository**:
   Update the package index and install the required packages to use repositories over HTTPS..
   ```bash
   sudo apt-get update
   sudo apt-get install ca-certificates curl gnupg
   ```

2. **Add Docker's official GPG key**:
   Install and configure the GPG key for Docker's repository.
   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   ```

3. **Add Docker's repository**:
   Configure the stable Docker repository.
   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```

4. **Install Docker and Docker Compose**:
   Install Docker and Docker Compose.
   ```bash
   sudo apt-get update
   sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
   ```

5. **Start and configure Docker**:
   Start Docker and configure it as a service.
   ```bash
   sudo systemctl start docker
   sudo useradd <username>
   sudo usermod -aG docker <username>
   sudo systemctl enable docker.service
   sudo systemctl enable containerd.service
   ```

6. **Verify Docker installation**:
   ```bash
   sudo docker version
   sudo docker compose version
   ```
---

## 5. Preconfiguring the Keycloak Server

1. **Move the certificates**:
   Copy the fullchain.pem and privkey.pem files to a location accessible by Docker, for example:
   ```bash
   mkdir -p /home/user/keycloak/certs
   cp /etc/letsencrypt/live/<your-domain>/fullchain.pem /home/user/keycloak/certs/
   cp /etc/letsencrypt/live/<your-domain>/privkey.pem /home/user/keycloak/certs/
   ```

2. **Set permissions**:
   Ensure Docker can access the certificate files.
   ```bash
   sudo chmod 655 /home/user/keycloak/certs/*
   ```

3. **File Structure**:
   The file structure should look like this:
   ```bash
   ├── keycloak.yml
   ├── certs
   │   ├── fullchain.pem  
   │   └── privkey.pem
   ```
## 6. Configuring Docker Compose for Keycloak
Here is an example docker-compose.yml configuration:

 ```yaml
version: '3'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    container_name: keycloak
    restart: always
    ports:
      - 80:8080
      - 443:8443
    volumes:
      - ./certs/fullchain.pem:/etc/x509/https/tls.crt
      - ./certs/privkey.pem:/etc/x509/https/tls.key
    environment:
      - KEYCLOAK_ADMIN=admin
      - KEYCLOAK_ADMIN_PASSWORD=password
      - KC_HOSTNAME=<your-domain>
      - KC_HTTPS_CERTIFICATE_FILE=/etc/x509/https/tls.crt
      - KC_HTTPS_CERTIFICATE_KEY_FILE=/etc/x509/https/tls.key
    command:
      - start-dev
   ```
## 7. Deploying and Testing the Keycloak Server

1. **Bring up the Keycloak container**:
   Run the following command to start the Keycloak service using Docker Compose.
   ```bash
   sudo docker-compose -f keycloak.yml up
   ```
1. **Verify the deployment:**:
Open a browser and navigate to https://<your-domain>. If everything is set up correctly, you should see the Keycloak admin interface.
