### Docker:

#### Pre-requisites:
1. Docker installed on your machine
2.  Docker extension installed on your vs code

[To know more about Docker](https://docker-curriculum.com)

#### React (Dockerfile):

1. Create a docker file for your project using vs code
  - Press `ctrl + shift + p`
  - Search `add docker files to workspace` and click that
  - Select  `Application option` that suits your  project
  - Provide port in which the project listens
  - Select compose file if you need for your project

![image](https://drive.google.com/uc?export=view&id=1NpaVBLQej2gt6Xr7_HXdd_hPsKq_vl2F)

![image](https://drive.google.com/uc?export=view&id=1gkVcp5M_VSUDWuiAwZILd0rwC8TxXGmG)

![image](https://drive.google.com/uc?export=view&id=1k2tjC7t-5-y1nIx15r7fX1Rw6xuT91UI)

![image](https://drive.google.com/uc?export=view&id=1cb3vj4i1HSdozTU4X7DRlqQARMACQUWd)

2.After docker file generated use this command to build the image

> docker build -t \<image name> .

(dot is important because it refers the docker file in the current folder)
`-t` is flag variable for tag 
Without `-t` docker will put some random names to the images

![image](https://drive.google.com/uc?export=view&id=11_3PAcunB9miuzyt487cSavZzojpcNkM)

I had two issue with react scripts 
1. React scripts are not found even though it is available in the node modules .
**Solution**: Install react scripts separately 
2. I installed react scripts version 3.4.1 in that version container exited after it started . 
**Solution**: Move to react scripts v3.4.0

Run the image using 
> docker run -d -p \<host port>:\<expose port>  \<image name>

![image](https://drive.google.com/uc?export=view&id=1-uHzobhKdGMgbD3063GfHaYNjWjnnEtP)

Check whether the container is running are not by going to `localhost:<host port>`

#### Angular (Dockerfile)

For angular there is an issue with generated docker file by the vs code. So the following template will be useful.

```
FROM node:12.7-alpine AS build
WORKDIR /usr/src/app
COPY . .
ARG build_mode=production_build
EXPOSE 8080
RUN npm cache clean --force \
    && npm i \
    && npm install --global http-server \
    && npm run ${build_mode} \
    && find * -maxdepth 0 -name 'dist' -prune -o -exec rm -rf '{}' ';'
CMD http-server /usr/src/app/dist --proxy http://localhost:8080?
```
Commands to run
> docker build -t \<tagname> --build-arg build_mode=stage_build .

> docker run -d -p 8080:8080 \<tagname>

#### .Netcore(Dockerfile):

1. Create a docker file for your project using  Visual Studio
  - Right click on API project and navigate to `add` and then  `docker support`
  - Select what kind of os need for your project (windows or linux)



![image](https://drive.google.com/uc?export=view&id=1xnrGxTKP98DCy2K819q9cUbo53aLn1u-) 

> docker build -t \<image name> -f “\<path to the docker file>”

> docker run -d -p \<host port>:\<expose port> \<image name>

`-d` is for detach mode (your terminal will be closed after container get started)

**Note** :
Run the docker build  where all the file is scoped to the Dockerfile.

#### Python (Dockerfile):

```
FROM python:3.8-slim-buster
WORKDIR /app
COPY requirements.txt requirements.txt
RUN pip3 install -r requirements.txt
COPY . .
CMD [ "python3", "-m" , "flask", "run", "--host=0.0.0.0"]
```

#### Docker Compose file: (Template)

```
version: "3.2"
services:

  testDb:
    container_name: testDb
    image: mcr.microsoft.com/mssql/server:2019-latest
    ports:
      - "1433:1433"
    environment:
      SA_PASSWORD: "balaji55!@"
      ACCEPT_EULA: "Y"
  shop:
    container_name: testDb
    build:
      context: .
      dockerfile: ShoppingAPI/Shopping.API/Dockerfile
    image: deathstroke45/shoppingapi:latest
    depends_on: testDb
    ports:
        - "8080:80"
```

To run this  
> docker compose up






