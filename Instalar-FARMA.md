## Pré-requisitos

```
nodejs
libpq-dev
postgresql
postgresql-contrib
```
## Instalação

### Clone o repositório do projeto utilizando o comando
 

 - `git clone https://github.com/dmarczal/FARMA.git`

### Instalar as gems necessárias
   

 - Executar `gem install bundler`
 - Executar `bundle install`

### Configure as váriaveis de ambiente    
 No diretorio do FARMA existe um arquivo .env.example, altere o nome para .env e coloque as iformações do seu banco.

 > FARMA_DATABASE_USERNAME=user

>  FARMA_DATABASE_PASSWORD=pwd


### Instalar Yarn
 - Atualizar NodeJs
   - Executar `sudo npm cache clean -f`
   - Executar `sudo npm install -g n`
   - Executar `sudo n stable`
 
 - Yarn
   - Executar `yarn install`

`  

### Crie banco e as tabelas do banco de dados

 - Executar `rails db:create`
 - Executar `rails db:migrate`

 
### Criar as páginas Sobre e Contato

 - Executar o comando  `rails db:seed`

## Levante o servidor e acesse a aplicação

 - Execute  `rails s`
 -   Acesse a  [FARMA](http://localhost:3000/)