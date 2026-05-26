-- busca primeiro localmente para rodar a imagem senão achar busca no repositório docker
docker run debian

-- lista containers em execução
docker ps

--lista containers pausados e em execução
docker ps -a

--faz download do container
docker pull mariadb

--lista todos os comandos disponiveis do docker
docker run --help

--stopa o container
docker stop container_ID

--pausa o container
docker pause container_ID

--starta o container
docker start container_ID

--exclui o container
docker rm container_ID

--executa container sem travar o terminal
docker run -d docker/example-voting-app-vote

--executa container com porta externa diponivel
docker run -d -P docker/example-voting-app-vote

--executa container com porta externa definida pelo usuário
docker run -d -p 3000: 80 dockersamples/static-site
docker run -d -p 8081:80 --name static-site-container dockersamples/static-site

--executa container por dois dias
docker run -d --name debian-container debian sleep 2d

--acessa o bash do container
docker exec -it debian-container bash

--pausa o container
docker pause debian-container

-- despausa o container
docker unpause debian-container

--lista imagens no pc
docker image ls

--mostra camadas das imagens
docker history id

--mostra camadas das imagens com mais detalhes
docker inspect id

--criando uma imagem

passo 1 cd ./curso-react-alurabooks/

passo 2 nano

passo 3 FROM node:20 WORKDIR /app COPY package.json . RUN npm install COPY . . ENTRYPOINT npm start

passo 4 Dockerfile

passo 5 docker build -t lucasrm/allbooks:1.1 .

passo 6 docker run -d -p 8080:3000 lucasrm/allbooks:1.1


-- publicando imagem no dockerhub
docker login -u <usuario
docker push <seu-nome-de-usuario-do-docker-hub>/app-node:1.0
