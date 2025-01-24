To achieve this goal we have to follow the next steps:
> 1. Configure EC2 instance
> 2. Configute Github Actions for Automation
> 3. Configure Docker Compose
> 4. Make the project visible through EC2
> 5. Test all the configurations done

## Configure EC2 Instance

**Deploy an EC2 Instance**
[Wiki Page for EC2](https://github.com/JU-DEV-Bootcamps/ERAS/wiki/AWS-EC2-Service)

**Connect to the instance already created by SSH**

`
ssh -i "mi-clave.pem" ec2-user@<Public IP of the Instance>
`

**Install Docker to the Instance Created**

```
sudo yum update -y
sudo amazon-linux-extras enable docker
sudo yum install -y docker
sudo service docker start
sudo usermod -a -G docker ec2-user
```

**Verify that docker it's installed**
```
docker --version
```

**Clone the repository and build the image**
Once we are connected to the Instance in EC2 have to clone our code then build the docker image

```
docker build -t ERAS .
```

**Execute the container**
Run the container with the Instance port to be used
```
docker run -d -p 80:3000 mi-api
```
Here we can see that the port 3000 it's the port of the container and the port 80 it's the open port of the Instace that it's open for it's access.

**Configure the Security Group**
1. Open the configuration panel of the instance in EC2
2. Edit the security group to allow the traffic through the port 80:
   * Protocol: TCP
   * Port: 80
   * Source 0.0.0.0/0 (This allows the access from everywhere)

**Test the connection**
Access to the project through the public IP of the instance
```
http://<Public IP of the Instance>/
```

## Configute Github Actions for Automation
To have Github Actions working we have to add a deploy.yml file in the repository, the deploy file has to look similar to this:
```name: Deploy to EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v3

    - name: Set up SSH
      uses: webfactory/ssh-agent@v0.5.3
      with:
        ssh-private-key: ${{ secrets.EC2_SSH_KEY }}

    - name: Deploy to EC2
      run: |
        ssh -o StrictHostKeyChecking=no ec2-user@<IP_PUBLIC_EC2> << 'EOF'
        cd /ruta/a/tu/repositorio
        git pull origin main
        docker-compose down
        docker-compose up -d --build
        EOF
```
Important Details:
- secrets.EC2_SSH_KEY:
  * Add the SSH key as secret to the repository
    * Settings > Secrets and variables > Actions
    * Create New Repository Secret
    * Name the secret as EC2_SSH_KEY
- IP_PUBLIC_EC2
  * Replace this with the public IP of the Instance


## Configure Docker Compose
In the project folder of the EC2 Instance create a docker-compose.yml file:
``` 
version: '3.8'
services:
  api:
    build:
      context: .
    ports:
      - "80:3000"
    restart: always
```

## Test the Configuration Done
- Make a commit and push it to the main branch
- Github Actions will execute the workflow:
  - It will clone the updated repository
  - Will run git pull in EC2 to get the last changes
  - Will restart and build the docker containers