# Jenkins + Docker on AWS: Learning Lab

This project is a small Node.js web app deployed to an AWS EC2 instance using Jenkins and Docker.

> This is a learning lab, not a production-ready architecture. Jenkins and the app share one EC2 instance.

## Repository

- GitHub repository: https://github.com/rajeshm2295/Daily_POC-s
- Clone URL: `https://github.com/rajeshm2295/Daily_POC-s.git`
- Pipeline file: `Jenkinsfile` at the repository root
- Branch: `main` (confirm this is the branch configured in GitHub and Jenkins)

## What each file does

| File | Purpose |
| --- | --- |
| `server.js` | The Node.js application. It responds to requests at `/` with a JSON health message. |
| `package.json` | Describes the app, its dependencies (including Express), and commands such as `npm start` and `npm test`. |
| `Dockerfile` | Instructions Docker uses to build an image containing Node.js, the app, and its dependencies. |
| `Jenkinsfile` | Pipeline instructions Jenkins follows to check out, test, build, and deploy the app. |

### How the Dockerfile works

```dockerfile
FROM node:20-alpine
```

Starts with a small image that already includes Node.js 20.

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory inside the image.

```dockerfile
COPY package*.json ./
```

Copies `package.json` and any matching package lock file from the repository into `/app` in the image. Docker uses these files to install the app's dependencies.

```dockerfile
RUN npm install --omit=dev
```

Installs production dependencies, including Express.

```dockerfile
COPY . .
```

Copies the rest of the repository files, including `server.js`, into `/app`.

```dockerfile
EXPOSE 3000
```

Documents that the app listens on container port 3000. This does not open a port in the EC2 security group.

```dockerfile
CMD ["npm", "start"]
```

Runs the `start` command from `package.json` when the container starts. That command runs `node server.js`.

## How a code change gets deployed

```text
Edit a file and commit it to GitHub
        ↓
Jenkins starts a build (manually, by polling, or by webhook)
        ↓
Jenkins checks out the latest repository code
        ↓
Jenkins runs the test command
        ↓
Docker builds a new image from the Dockerfile
        ↓
Jenkins starts a container from that image
        ↓
The app responds to browser requests
```

A GitHub commit does **not** automatically start Jenkins unless a webhook or polling trigger is configured. You can also start a build manually using **Build Now** in Jenkins.

The current `npm test` command only prints “Tests passed”; it is a placeholder, not a test of the app's behavior.

## Network and ports

Without Nginx:

```text
Browser → EC2 port 80 → container port 3000 → server.js
```

With Nginx and HTTPS:

```text
Browser → EC2 port 443 → Nginx → localhost port 3000 → container → server.js
```

Jenkins normally uses port 8080. Keep it restricted to your own IP; do not expose it to everyone.

## Docker Hub integration

Docker Hub can store versioned images so they can be downloaded by other servers. The example below builds and pushes an image tagged with the Jenkins build number, then deploys that same version.

### Configure a Jenkins credential

1. Create a Docker Hub access token in Docker Hub.
2. In Jenkins, open **Manage Jenkins → Credentials** and add a credential:
   - Kind: **Username with password**
   - Username: your Docker Hub username
   - Password: your Docker Hub access token
   - ID: `dockerhub-creds`
3. Do not put the token in this repository or directly in the Jenkinsfile.

Replace `YOUR_DOCKERHUB_USERNAME` in the Jenkinsfile with your Docker Hub username:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'node-demo-app'
        IMAGE = 'YOUR_DOCKERHUB_USERNAME/node-demo-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm -v "$PWD":/app -w /app node:20-alpine npm test'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t "$IMAGE:$BUILD_NUMBER" .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set -eu
                        echo "$DOCKERHUB_TOKEN" | docker login \
                          --username "$DOCKERHUB_USER" --password-stdin
                        docker push "$IMAGE:$BUILD_NUMBER"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    set -eu
                    docker pull "$IMAGE:$BUILD_NUMBER"
                    docker rm -f "$APP_NAME" || true
                    docker run -d --name "$APP_NAME" --restart unless-stopped \
                      -p 127.0.0.1:3000:3000 \
                      "$IMAGE:$BUILD_NUMBER"
                '''
            }
        }
    }
}
```

The image tag is the Jenkins build number, for example:

```text
your-dockerhub-username/node-demo-app:5
```

This lab builds and deploys on the same EC2 instance. In a larger setup, Jenkins could build and push the image while a separate service deploys it.

## Nginx and HTTPS

HTTPS certificates normally require a domain name. Point a DNS A record for your domain to an EC2 Elastic IP. An Elastic IP avoids the address changing when the instance is stopped and started.

Install Nginx and Certbot on the EC2 instance:

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
```

Create `/etc/nginx/sites-available/node-demo-app` and replace `app.example.com` with your domain:

```nginx
server {
    listen 80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site and check the Nginx configuration:

```bash
sudo ln -s /etc/nginx/sites-available/node-demo-app \
  /etc/nginx/sites-enabled/node-demo-app
sudo nginx -t
sudo systemctl reload nginx
```

After DNS points to the EC2 Elastic IP, request a certificate:

```bash
sudo certbot --nginx -d app.example.com
```

Allow inbound TCP ports 80 and 443 in the EC2 security group for web traffic. Restrict SSH (port 22) to your IP. Keep Jenkins (port 8080) restricted to your IP as well.

## Re-create the lab on a new EC2 instance

1. Launch Ubuntu Server 24.04 on EC2 and select an SSH key pair.
2. Configure the security group: allow SSH (22) from your IP; allow Jenkins (8080) from your IP while setting up; allow HTTP (80) if serving the app publicly.
3. Connect to the instance using SSH.
4. Install Java and Docker:

   ```bash
   sudo apt update
   sudo apt install -y fontconfig openjdk-21-jre docker.io
   sudo systemctl enable --now docker
   ```

5. Install Jenkins using the current official [Jenkins Linux installation instructions](https://www.jenkins.io/doc/book/installing/linux/). Use the signing-key URL and repository setup currently documented there. If APT reports `NO_PUBKEY`, fix the repository key; do not disable signature verification.
6. Start Jenkins:

   ```bash
   sudo apt update
   sudo apt install -y jenkins
   sudo systemctl enable --now jenkins
   ```

7. Allow the Jenkins service account to access Docker:

   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   sudo -u jenkins docker ps
   ```

   Docker access grants powerful control of the server. Only do this on an instance you control.

8. Open Jenkins at `http://EC2-PUBLIC-IP:8080`. Get the initial setup password on the instance:

   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```

9. In Jenkins, create a **Pipeline** job. Choose **Pipeline script from SCM**, select **Git**, and enter:
   - Repository URL: `https://github.com/rajeshm2295/Daily_POC-s.git`
   - Branch specifier: `*/main` (confirm the branch name in GitHub)
   - Script path: `Jenkinsfile`
10. Save the job and select **Build Now**. Review the build’s **Console Output** if it fails.

A `t3.micro` has only 1 GiB of RAM, which can be tight for Jenkins and Docker builds. AWS charges can also apply for instance runtime, storage, and other resources; check current AWS pricing.

## Interview summary

> “I created a Node.js Express app and stored it in GitHub. Jenkins checks out the repository and follows the pipeline defined in the Jenkinsfile. The pipeline runs a test command, builds a Docker image using the Dockerfile, and deploys a container on an Ubuntu EC2 instance. The app listens on port 3000. For a production-style setup, I can push versioned images to a registry such as Docker Hub or Amazon ECR, then deploy them behind a managed container service or load balancer with HTTPS. This lab runs Jenkins and the application on one EC2 instance, so it is for learning rather than high availability.”
````
