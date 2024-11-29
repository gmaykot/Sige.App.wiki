## Escolher Sistema Operacional
Sitema operacional Debian 12

## Atualizações Iniciais
Acessar o terminal e executar os comandos
* sudo apt update
* sudo apt upgrade
* sudo apt autoremove
* sudo reboot

## Instalação do NgInx
* sudo apt install nginx
* sudo systemctl status nginx
* sudo apt install ufw
* sudo ufw allow 'Nginx Full'

## Instalação do Certbot (certificados)
* sudo apt install certbot python3-certbot-nginx

### Edite o arquivo deixando apenas o bloco de código abaixo
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;

events {
	worker_connections 768;
	# multi_accept on;
}
http {
	include /etc/nginx/mime.types;

	# Servidor para o redirecionamento de HTTP para HTTPS
	server {
		listen 80;
		server_name marcozero.tech www.marcozero.tech hmg.marcozero.tech server.marcozero.tech server-hmg.marcozero.tech;

		# Redireciona todas as requisições HTTP para HTTPS
		return 301 https://$host$request_uri;
	}
}
Após isso, execute o comando `sudo certbot --nginx` e preencha as opções.

#### Substitua o arquivo `nginx.conf` na pasta /etc/nginx e execute:
* sudo systemctl restart nginx
* Crie as pastas **hmg/web**, **hmg/api**, **prd/web** e **prd/api** dentro de /var/www
* Exclua a pasta **html** dentro de /var/www
* systemctl restart nginx

## Instalação .Net 8 SDK
* wget https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
* sudo dpkg -i packages-microsoft-prod.deb
* rm packages-microsoft-prod.deb
* apt update
* sudo apt-get install -y dotnet-sdk-8.0
* sudo apt-get install -y dotnet-runtime-8.0

## Instalação Docker
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
* echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
* sudo apt update
* sudo apt install docker-ce docker-ce-cli containerd.io
### Configuração opcional: sudo usermod -aG docker $USER

## Instalação MySQL (Docker)
* Copiar arquivo docker-compose.yml
* docker compose up -d
















