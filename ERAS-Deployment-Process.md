
![ERAS Deployment Process](https://github.com/user-attachments/assets/992ee3b3-a467-4143-ac82-d25677fde225)


As we can see there are multiple stages during the deployment process, to configure EC2 and Github Actions we can follow the next wiki pages:
- [Configure EC2 & Github Actions](https://github.com/JU-DEV-Bootcamps/ERAS/wiki/EC2-Deployment-Automation)
- [EC2 Basics](https://github.com/JU-DEV-Bootcamps/ERAS/wiki/AWS-EC2-Service)

# Implement deployment Process

## EC2 Configuration
The commands to install docker on the EC2 ubuntu instance were:
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu
```
Install docker compose (v2.32.4) for managing containers
```
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v2.32.4/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
```
The security group inbound rules were changed for the instance:
* PORTS: 80 - HTTP, 443 - HTTPS (Frontend - SPA access)
* PORTS: 8443 - TCP (Keycloak server)
* PORT: 8080 - TCP (Backend - swagger access - without SSL)

## Steps to Complete a Successful Deployment

By using the workflows stablished at each repository, the deployment process should be completed successfully.
First at the ERAS repository, the workflow is in charge of taking the submodules commit references for each repository and set them at the EC2 instance as the versions to be deployed. This process is done whenever a change is push to the main branch.
