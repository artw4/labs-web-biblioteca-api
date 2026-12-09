# labs-web-biblioteca-api

# Como Rodar O Projeto?
# 1. Instalar as dependências do PHP
composer install

# 2. Criar o arquivo de configuração e gerar a chave da aplicação
cp .env.example .env
php artisan key:generate

# 3. Criar as tabelas no banco de dados
php artisan migrate

# 4. Subir o servidor local
php artisan serve
