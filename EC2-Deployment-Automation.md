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



## Configure Docker Compose


## Make the project visible through EC2