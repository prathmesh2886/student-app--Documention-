# 🧾 1. Create a README.md file
# 🐳 MySQL Dockerfile Setup

## 📌 1. Launch EC2 Instance (Ubuntu)
Connect to your EC2 instance and go to the root directory:

```bash
sudo -i
apt update
```

# ⚙️ 2. Install Docker

Install Docker on Ubuntu:
```bash
apt install docker.io -y
```
# 🧾 3. Create Dockerfile

Open a new Dockerfile:
```bash
nano Dockerfile
Paste the following Dockerfile content:
# Use official MySQL base image
FROM mysql:latest

# Set environment variables
ENV MYSQL_ROOT_PASSWORD=root
ENV MYSQL_DATABASE=mydb

# Expose MySQL default port
EXPOSE 3306

```
Save and exit.

# 4. Build Docker Image

Build the Docker image using the Dockerfile:
```bash
docker build -t mysql-image .
```
#5 . Run MySQL Container
```bash 

Run the container from your image:

docker run -d -p 3306:3306 --name mysql-container mysql-image
```
#  6. Verify Container
```bash

Check running containers:

docker ps


Access the container shell (optional):

docker exec -it mysql-container
```
#  7. Test MySQL
```bash

Inside the container, login to MySQL:

mysql -u root -p
```

Enter password: root
