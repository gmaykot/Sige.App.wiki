## Atualizações Iniciais
Acessar o terminal e executar os comandos
* sudo apt update
* sudo apt upgrade -y
* sudo apt autoremove
* apty install gnupg
* sudo reboot
* sudo timedatectl set-timezone America/Sao_Paulo
* source /etc/default/locale
## FIX: Atualização das configurações do OpenSSL (caso for versãop maior que 1.1.1)
Editar o arquivo /etc/ssl/openssl.cnf
Inserir as seguintes linhas no final do arquivo

[openssl_init]
ssl_conf = ssl_configuration
[ssl_configuration]
system_default = tls_system_default
[tls_system_default]
MinProtocol = TLSv1
CipherString = DEFAULT@SECLEVEL=0

## Instalação do NgInx
* sudo apt install nginx -y
* sudo systemctl status nginx
* sudo apt install ufw -y
* sudo ufw allow 'Nginx Full'

## Instalação do Certbot (certificados)
* sudo apt install certbot python3-certbot-nginx -y

### Edite o arquivo deixando apenas o bloco de código abaixo
user www-data;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;

events {
	worker_connections 768;
}
http {
	include /etc/nginx/mime.types;

	server {
		listen 80;
		server_name marcozero.tech www.marcozero.tech hmg.marcozero.tech server.marcozero.tech server-hmg.marcozero.tech;
		return 301 https://$host$request_uri;
	}
}
* sudo certbot --nginx
* sudo systemctl restart nginx

#### Substitua o arquivo `nginx.conf` na pasta /etc/nginx e execute:
* Substituua a pasta /var/www
* sudo systemctl restart nginx

## Instalação serviços
Copiar arquivos sige-dotnet-hmg.service e sige-dotnet-prd.service para a pasta /etc/systemd/system
* systemctl enable sige-dotnet-hmg.service
* systemctl enable sige-dotnet-prd.service

## Instalação .Net 8 SDK
* wget https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
* sudo dpkg -i packages-microsoft-prod.deb
* rm packages-microsoft-prod.deb
* apt update
* sudo apt-get install -y dotnet-sdk-8.0

## Instalação MySQL
* wget https://repo.mysql.com/mysql-apt-config_0.8.33-1_all.deb
* dpkg -i mysql-apt-config_0.8.33-1_all.deb
* apt update
* apt install mysql-server
* Liberar acesso remoto root
* Rodar script de criação de usuário e base de dados

### Rodar GitHub Pipelines
## Instalar DropBox para backup
### Habilitar serviço de backup de banco de dados