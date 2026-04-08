## Comandos de Execução e Validação

### 1️⃣ Subindo os serviços

```bash
docker-compose up -d
```
### 3️⃣ Verificando logs dos containers

#### Logs do db-auth
```bash
docker logs db-auth
```

### 4️⃣ Teste de conectividade

```bash
docker exec -it web-auth ping -c 3 db-auth
```

├── app
│   ├── index.html
├── docker
│   ├── nginx
│       ├── Dockerfile
│       ├── nginx.conf
│   
├── docker-compose.yml
├── README.MD

## /app
Contém o arquivo estatico que é copiado pela imagem
do nginx para ser servido na URL:
http://localhost:8080/

## /docker
Este diretório contém os dockerfiles dos serviços e 
configuração das imagens

## /docker/nginx
contém imagem do nginx e sua configuraçã em nginx.conf 
e ele apenas copia os arquivos .html de /app e armazena
no diretório /usr/share/nginx/html padrão de arquivos estaticos do nginx.