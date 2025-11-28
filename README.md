# Projeto: MySQL com Docker e Docker Compose

Este projeto demonstra como utilizar o MySQL em containers Docker, tanto com um Dockerfile simples quanto com o Docker Compose para facilitar a configuração e execução.

## Dockerfile

```dockerfile
# Imagem base do MySQL versão 8.0
FROM mysql:8.0

# Define o timezone do container
ENV TZ=America/Sao_Paulo

# Expõe a porta padrão do MySQL
EXPOSE 3306
```

**Explicação:**
- `FROM mysql:8.0`: Utiliza a imagem oficial do MySQL na versão 8.0 como base.
- `ENV TZ=America/Sao_Paulo`: Define o timezone do container para São Paulo.
- `EXPOSE 3306`: Expõe a porta padrão do MySQL para acesso externo.

> **Atenção:**
> A instrução `EXPOSE` apenas documenta que o container escuta na porta especificada, mas não publica a porta automaticamente para o host. Ao rodar o container diretamente pelo terminal, é necessário mapear a porta usando a opção `-p`, por exemplo: `-p 3306:3306`. Sem esse mapeamento, o serviço não ficará acessível fora do container.

## docker-compose.yml

```yaml
services:
	mysql:
		build:
			context: .
			dockerfile: DOCKERFILE
		container_name: mysql_container
		ports:
			- "3306:3306"
		environment:
			MYSQL_ROOT_PASSWORD: rootpassword
			MYSQL_DATABASE: mydatabase
			MYSQL_USER: myuser
			MYSQL_PASSWORD: mypassword
		volumes:
			- ./data:/var/lib/mysql
		command: >
			mysqld --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
```

**Explicação:**
- `build`: Constrói a imagem usando o Dockerfile presente no diretório atual.
- `container_name`: Nome do container gerado.
- `ports`: Mapeia a porta 3306 do host para o container (acesso ao MySQL).
- `environment`: Define variáveis de ambiente para configuração inicial do MySQL (senha do root, banco, usuário e senha).
- `volumes`: Persiste os dados do MySQL em um diretório local (`./data`).
- `command`: Configura o MySQL para usar UTF-8 como padrão.

## Passo a passo para rodar pelo terminal

### 1. Build manual usando Docker

```powershell
# Construa a imagem
docker build -t mysql-custom .
```
<br>

![Print do build da imagem](prints/build-imagem.png)

# Rode o container

```powershell
docker run -d --name mysql_container -p 3306:3306 -e MYSQL_ROOT_PASSWORD=rootpassword -e MYSQL_DATABASE=mydatabase -e MYSQL_USER=myuser -e MYSQL_PASSWORD=mypassword -v ${PWD}/data:/var/lib/mysql mysql-custom
```
<br>

![Print rodando o container](prints/run-container.png)

### 2. Usando Docker Compose

```powershell
# Suba o serviço definido no docker-compose.yml
docker-compose up --build -d
```
<br>

![Print do docker-compose up](prints/docker-compose-up.png)


### Verificando containers em execução

```powershell
docker ps
```
<br>

![Print do docker ps](prints/docker-ps.png)

# Para parar e remover os containers

```powershell
docker-compose down
```
<br>

![Print do docker-compose down](prints/docker-compose-down.png)

## Observações
- Certifique-se de que a porta 3306 está livre no seu sistema.
- Os dados do banco serão persistidos na pasta `data` do projeto.
- Para acessar o MySQL, utilize um cliente apontando para `localhost:3306` com as credenciais definidas.
- Nunca suba credenciais de produção em um repositório público.
