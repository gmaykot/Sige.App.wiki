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
events{}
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
Aapós isso, execute o comando `sudo certbot --nginx` e preencha as opções.

#### Substitua o arquivo `nginx.conf` na pasta /etc/nginx e execute:
* sudo systemctl restart nginx



