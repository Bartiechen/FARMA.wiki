## Prerequisite
* > nodejs
* > libpq-dev
* > postgresql
* > postgresql-contrib
## Instalation
Clone the project repository using the command

`git clone https://github.com/dmarczal/FARMA.git`
## The project need this gems

`Run gem bundler install`

`Run bundle install`

## Set the Environment variables

    export GMAIL_USERNAME=username
    export GMAIL_PASSWORD=senha

    export FARMA_DATABASE_USERNAME=username
    export FARMA_DATABASE_PASSWORD=senha
***


## Install Yarn

* Update NodeJs

  * Run `sudo npm cache clean -f`
  * Run `sudo npm install -g n`
  * Run `sudo n stable`
* Yarn

  * Run `yarn install`

## Create database and tables

* DB: Run `rails db:create`
* Table: Run `rails db:migrate`

## Seed your DB

Run `rails db:seed`

Start server and access de application

Run `rails s`
[FARMA](localhost:3000/FARMA)
