# Requirements to get started

## Install the app local system

### Create a repository for your project  

> mkdir rri

> cd rri

### Install the app

#### Frontend

> git clone https://github.com/cylab-africa/RRI_frontend.git

> cd RRI_frontend

Install dependencies 

> npm install

Run the project in dev mode

> npm start

![image](https://github.com/cylab-africa/RRI_frontend/assets/93278370/9091631a-c257-4522-95e4-39926fe17dc7)

### Backend
 
#### ENVIRONMENT

Linux systems, Windows systems are all valid systems capable of running the project.
Have Node js 16 or Later installed on the system.
Have Postgres 13 or Later
Clone the project from [rri frontend](https://github.com/cylab-africa/RRI_frontend) and [rri backend](https://github.com/cylab-africa/RRI_backend) and install dependencies

--clone the backend and the fronend projects

>git clone https://github.com/cylab-africa/RRI_backend.git

--CD the backend project

>cd RRI_backend

>npm install

>cd ../


#### Configure prisma in the dev environment and connect the DB

Create a Database in Postgres and call it {test} (You can use the default user bcz this is a dev env)

USER: “postgres” PASSWORD: “ ”

>sudo -i -u postgres

....

#CREATE DATABASE test

ADD THE .env FILE FOR PRISMA

>cd RRI_backend/src/config

>touch .env

INSIDE the file ADD

''' DATABASE_URL="postgresql://postgres:123@localhost:5432/test" '''

Database migration

> cd RRI_backend

> npm install prisma --save -dev

> cd RRI_backend/scr/db/config

> npx prisma migrate dev --name {anyNameYouWant}

Initialize the database by adding questions

Run the following command

>node RRI_backend/src/utilities/addQuestions.js

RUN THE PROJECT
You can now run the backend and frontend apps

---Run the backend app

>cd RRI_backend

>npm start

---Run the frontend app

>cd RRI_frontend

>npm start


## Deployment guidelines 

The app is currently deployed on Mosip cluster and the following instructions assumes that it is still the case

### Create Github Workflow

#### 1. In the project root folder 

Create the folder

> mkdir github/workflows

Create yml file 

> touch main.yml

The file content

``` name: Push Docker Image to DockerHub # Deploy
on:
<!-- This triggers the deployment when you push/merge code on the main branch  -->
  push:
    branches: [ main ]
<!-- Some of the jobs  -->
jobs:
  docker-build-image:
    runs-on: ubuntu-latest
    steps:
      -
        name: Set up QEMU
        uses: docker/setup-qemu-action@v2
      -
        name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      -
        name: Login to Docker Hub
        uses: docker/login-action@v2
        <!-- Replace this with your dockerhub account credetials : https://docs.docker.com/docker-id/  -->
        <!-- To get the password, https://hub.docker.com/settings/general -->
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_PASSWORD }}
      -
        name: Build and push
        uses: docker/build-push-action@v3
        with:
          push: true
          tags: ${{ secrets.DOCKERHUB_USERNAME }}/${{ secrets.IMAGE_NAME }}:latest  ## Go to latest
```

***Note: You should create a repository first toget the IMAGE_NAME. Ex: 0780000000/test. Here test is the image name***

#### 2. Add secretes on github 

- Go to the project repository on github

- Then settings

- Then ***Secretes and variables*** under ***security***

- Add the three variables which are ***DOCKUHUB_PASSWORD***, ***DOCKERHUB_USERNAME***, and ***IMAGE_NAME***


***These will be used by the workflow to create an action on github which will at the end push the app to Hockerhub.***

#### 3. Back to the project root folder to create a ***Dockerfile*** for deplyment

> cd ./ 

> touch Dockerfile

The file content

```
# Base image 
FROM node:18-alpine3.15
# Working dir
WORKDIR /usr/src/app


# Copy package.json and package-lock.json to the working directory
COPY package*.json ./

# Install app dependencies
RUN npm install

COPY . .

# Expose 3000
EXPOSE 3000

RUN npm build

RUN npm install -g serve


CMD ["serve", "-s", "bild"]
```
