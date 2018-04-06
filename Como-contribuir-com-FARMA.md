# Contribuindo com FARMA

## Fork
Primeiramente realize o fork do [repositório](https://github.com/dmarczal/FARMA)
 
![Fork](https://i.snag.gy/v0eVDB.jpg)

## Download do seu fork
Entre em seu perfil do https://github.com/YourUser
Procure pelo repositório FARMA

![](https://i.snag.gy/G1fHxd.jpg)

### Clone ele para seu computador

![](https://i.snag.gy/Bcx7RP.jpg)

Executar `git clone https://github.com/YourUser/FARMA.git`

### Entrar no diretorio

`cd FARMA`

### Apontar para o projeto original

`git remote add upstream https://github.com/dmarczal/FARMA.git`

Agora temos dois repositorios em disco:
1. o _**origin**_, que aponta para seu fork do projeto no GitHub. Você tem acesso de leitura e gravação nesse remoto.
2. o _**upstream**_, que aponta para o repositório principal do projeto no GitHub. Você só tem acesso de leitura nesse remoto.

## Desenvolvendo sua contribuição
Vá para a branch master

 Executar `git checkout master`

Atualize os dois repositórios

 Executar `git pull upstream master && git push origin master`

Crie sua branch para desenvolver as suas contribuições, defina um nome que lembre o que você está desenvolvendo. 

 Executar `git checkout -b name-your-branch`

## Criando Pull Request

Após terminar de desenvolver você precisa enviar uma requisição para que sua contribuição seja adicionada ao diretório principal, para isso utilizamos o pull request.

Primeiro adicionar suas mudanças

 Executar `git add .`

Primeiro commite as suas mudanças, coloque uma mensagem para definir o que foi feito

 Executar `git commit -m "Your message"`

Enviar suas mudanças

 Executar `git pull upstream master && git push -u origin name-your-branch`

O comando cria um branch em seu projeto/fork no GitHub. A flag -u faz a amarração desse branch com seu remoto; assim, no futuro, você pode simplesmente digitar git push origin.

Volte ao navegador e acesse o fork do seu projeto (https://github.com/YourUser/FARMA) e você verá que seu novo branch está listado no topo com um conveniente botão “Compare & pull request”

![](https://snag.gy/J3q6LY.jpg)

Após clicar em "Compare & pull request" você pode enviar um comentário sobre o seu pull request

![](https://d1ro8r1rbfn3jf.cloudfront.net/ms_22052/IdcqSQTxjQphPchITKgrtrSnrtJGQe/Comparing%2Bmaster...foo-bar%2B%25C2%25B7%2Bkevinburke%252Frequest%2B2015-08-30%2B17-37-30.png?Expires=1523120517&Signature=BodIpZZ8l7jF1rZa6Cs7mwPM04E79B-QyLtCpbBNpnNI5Qg00DZWhS~RRqOPFkBhs5ReiriM56NviG80DgUppn4S39VINbOw9d0Y0vpRATotADf5oy9vu2SqNC4-lKWWaSdv3pF66vuSfO2~OWLppiBnTtQ-3nUntF-h999LgLig5Q0yNw8gMAZM-jtZ0js0VgeXcEswDJQAetg9ZCA87eAqO84sV0XLeixi9s8LAkmXTC~On49VWnDiB2GXflLSwIyhwPCj5KJTUcu5KdTno41ReNAMX16J5azeTqMeATQUrlflTREh7lh32GSi4VVODLiMek4rb9MgH6MXGFI7QA__&Key-Pair-Id=APKAJHEJJBIZWFB73RSA)

Feito isso é só esperar o administrador do repositório de origem aceitar ou recusar, se recusado lembre-se de sempre chegar as mensagens que irão vir junto com a recusa, nelas sempre estarão presentes os motivos da recusa.