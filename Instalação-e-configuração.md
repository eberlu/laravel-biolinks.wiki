Após baixar o projeto, instale as dependências do composer (seguindo padrão do laravel de instalação e configuração de projetos):

    composer install 

Certifique-se também de preencher corretamente o arquivo **.env** que se encontra na raíz do projeto com as informações de acesso do seu banco de dados mysql, feito isso, rode o comando abaixo para migrar as tabelas necessárias:

    php artisan migrate