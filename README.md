# API: 

Requisitos do Servidor:
É necessário `PHP 8.2` ou superior, com as seguintes extensões instaladas:
-intl;
-mbstring;
Além disso, certifique-se de que as seguintes extensões estão habilitadas no seu PHP:
-json (habilitado por padrão - não desative);\
-mysqlnd se você planeja usar MySQL;\
-libcurl se você planeja usar a biblioteca HTTP\CURLRequest;\

Banco de Dados:\
-Instale o MySQL.\

Configuração:\
-Copie o arquivo `env` para `.env` e adapte para sua aplicação, especificamente o baseURL
e quaisquer configurações de banco de dados.\
-Defina `JWT_SECRET` no ambiente do servidor (ou no `.env` local) com um segredo novo e aleatório de pelo menos 32 bytes. Gere-o localmente com `php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'` e não salve o resultado no Git. Se usou a chave antiga, a troca invalida os tokens existentes.\
-Recomenda-se que crie um banco com nome de `TestDelta` ou altere para um nome que você deseja usar.\

Executando o Projeto:\
-Após configurar o arquivo .env, execute o comando php spark migrate para gerar as tabelas e colunas no banco.\
-Para executar a API, utilize o comando `php spark serve`.\


# FRONT-END:

Node.js 20.19+ (na linha 20) ou 22.12+.

Iniciando o Projeto:
Para iniciar o projeto, execute o comando `npm ci`.

Após concluir a instalação, execute o comando `npm run dev`.
