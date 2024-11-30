## Atualizações Iniciais
Acessar o terminal e executar os comandos
* sudo apt update
* sudo apt upgrade -y
* sudo apt autoremove
* sudo reboot
* sudo timedatectl set-timezone America/Sao_Paulo
* source /etc/default/locale
## FIX: Atualização das configurações do OpenSSL (caso for versãop maior que 1.1.1)
Editar o arquivo /etc/ssl/openssl.cnf
Inserir as seguintes linhas no final do arquivo

[openssl_init]
ssl_conf = ssl_configuration    # Section must be registered here
# I adding new section in the end of the file:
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
* sudo certbot --nginx
* sudo systemctl restart nginx

#### Substitua o arquivo `nginx.conf` na pasta /etc/nginx e execute:
* Substituua a pasta /var/www
* sudo systemctl restart nginx

## Instalação .Net 8 SDK
* wget https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
* sudo dpkg -i packages-microsoft-prod.deb
* rm packages-microsoft-prod.deb
* apt update
* sudo apt-get install -y dotnet-sdk-8.0
* sudo apt-get install -y dotnet-runtime-8.0 (standby)

## Instalação Docker
* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* sudo install gpg
* curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
* echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
* sudo apt update
* sudo apt install docker-ce docker-ce-cli containerd.io
### Configuração opcional: sudo usermod -aG docker $USER

## Instalação MySQL (Docker)
* wget https://repo.mysql.com/mysql-apt-config_0.8.33-1_all.deb
* dpkg -i mysql-apt-config_0.8.33-1_all.deb
* apt update
* apt install mysql-server
* Rodar script de criação de usuário e base de dados

### Dar privilégio aos usu