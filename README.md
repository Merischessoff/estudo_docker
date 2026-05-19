## Propósito
Projeto utilizado para estudar docker.

Criando uma imagem

passo 1
cd ./curso-react-alurabooks/

passo 2
nano

passo 3
FROM node:20
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
ENTRYPOINT npm start

passo 4
Dockerfile

passo 5
docker build -t lucasrm/allbooks:1.1 .

passo 6
docker run -d -p 8080:3000 lucasrm/allbooks:1.1
