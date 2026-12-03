# Persistent Volume in Docker: Docker Volumes and Bind Mounts
Containers are ephemeral in nature meaning the data in them also are also ephemeral. This can cause several issues especially around communication between containers, checking logging issues on containers and container to host communication. Solution for this is providing docker volumes or bind mount

## Task 1: Create a Bind Mount on host machine and Nginx Container
The goal is to deploy an Nginx web server with a persistent volume with app logs that can persist regardless of creation or deletion od containers
1. Pull the required image from docker registry using:
   
```bash
docker pull nginx:alpine
```
2. Create the specific directory on the host machine where the containers created would have access to 
   
```bash
mkdir -p "$HOME/nginx-logs"

```
3. create the bond mounts using:
```bash
docker run -v <host-path>:<container-path> <image-name>
```
where 
-v is volume
Hostpath is the exact path on your host machine where the mount will be created
Container path is the exact path on your container that would be mounted on the host machine

```bash
docker run -d \
--name myweb \
-p 80:80 \
-v "$HOME/nginx-logs:/var/log/nginx" \
nginx:alpine
```
4. verify the container is running usimg **docker ps**
   
![](Image/dockerps2.png)

this would display the port it was binded on 
```
0.0.0.0:80->80/tcp
```

5. confirm the nginx container is runnig
   
![](Image/nginxsite.png)  

6. Stop and remove the container and then check the files in the host path created using
```bash
ls -l "$HOME/nginx-logs
```
The access.log and error.log files still exist and the access log retains its content.

![](Image/content.png) 

## Task 2 — Share Persistent Data Using a Docker Volume
Goal is to deploy two simple application containers that share data through a Docker Volume. Verify that the data remains after both containers are removed and recreated.

1. create the backened and frontend folders
   
```bash
  mkdir -p "$HOME/two-tier-app/backend"

  mkdir -p "$HOME/two-tier-app/frontend"



  touch "$HOME/two-tier-app/backend/Dockerfile"

  touch "$HOME/two-tier-app/backend/index.js"



  touch "$HOME/two-tier-app/frontend/Dockerfile"

  touch "$HOME/two-tier-app/frontend/index.js"

```
2. Create the Custom Network and Docker Volume

```bash
   docker network create mynetwork

   docker volume create shared-data
```

3. Create the Backend Application

Create the backend application file:

```js
cat > "$HOME/two-tier-app/backend/index.js" <<'EOF'
const express = require('express');
const fs = require('fs');
 
const app = express();
const dataFile = '/data/message.txt';
 
app.get('/write', (req, res) => {
const message = req.query.message || 'Hello from Backend!';
fs.writeFileSync(dataFile, message);
res.send(`Data written: ${message}`);
});
 
app.listen(80, () => {
console.log('Backend running on port 80');
});
EOF
```

Create the backend Dockerfile:
```
cat > "$HOME/two-tier-app/backend/Dockerfile" <<'EOF'
FROM node:20-alpine
WORKDIR /app
RUN npm init -y && npm install express
COPY index.js .
EXPOSE 80
CMD ["node", "index.js"]
EOF
```


4.  Build and Run the Backend Container

```
cd "$HOME/two-tier-app/backend"

docker build -t backend-app:latest .
```
5. Run the backend container including the volume and network
```
docker run -d \
--name backend \
--network mynetwork \
-v shared-data:/data \
backend-app:latest
```
6. Create the Frontend Application

Create the frontend application file:
```
cat > "$HOME/two-tier-app/frontend/index.js" <<'EOF'
const express = require('express');
const fs = require('fs');
 
const app = express();
const dataFile = '/data/message.txt';
 
app.get('/', (req, res) => {
if (fs.existsSync(dataFile)) {
res.send(fs.readFileSync(dataFile, 'utf8'));
} else {
res.send('No data found.');
}
});
 
app.listen(80, () => {
console.log('Frontend running on port 80');
});
EOF
```

Create the frontend Dockerfile:
```
cat > "$HOME/two-tier-app/frontend/Dockerfile" <<'EOF'
FROM node:20-alpine
WORKDIR /app
RUN npm init -y && npm install express
COPY index.js .
EXPOSE 80
CMD ["node", "index.js"]
EOF
```
7. Build and Run the Frontend Container including the volume and network
```
cd "$HOME/two-tier-app/frontend"
docker build -t frontend-app:latest .
```
Run the frontend container:

```
docker run -d \
--name frontend \
--network mynetwork \
-v shared-data:/data \
-p 80:80 \
frontend-app:latest
```

Both containers mount the same shared-data volume

 8. confirm the the container is runnig
   
![](Image/nginxsite.png)  
