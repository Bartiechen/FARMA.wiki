# Contributing to FARMA

## Fork
First perform the fork of the [repository](https://github.com/dmarczal/FARMA)
 
![Fork](https://i.snag.gy/v0eVDB.jpg)

## Get your fork
Access your profile https://github.com/YourUser
Find repository FARMA

![](https://i.snag.gy/G1fHxd.jpg)

### Clone it to your computer

![](https://i.snag.gy/Bcx7RP.jpg)

Run `git clone https://github.com/YourUser/FARMA.git`

### Enter directory

`cd FARMA`

### Point to original repository

`git remote add upstream https://github.com/dmarczal/FARMA.git`

Now we have two repositories on disk:
1. o _**origin**_, which points to your project fork on GitHub. You have read and write access on this remote.
2. o _**upstream**_, which points to the main project repository in GitHub. You only have read access on this remote.

## Developing your contribution

Go to the master branch

 Run `git checkout master`

Update the two repositories

 Run `git pull upstream master && git push origin master`

Create your branch to develop your contributions, define a name that reminds you of what you are developing. 

 Executar `git checkout -b name-your-branch`

## Criando Pull Request

After finishing developing you need to submit a request for your contribution to be added to the main repository, for this we use the pull request.

Primeiro adicionar suas mudanças

 Executar `git add .`

Primeiro commit as mudanças, coloque uma mensagem para definir o que foi feito

 Executar `git commit -m "Your message"`

Enviar suas mudanças

 Executar `git pull upstream master && git push -u origin name-your-branch`

O comando cria um branch em seu projeto no GitHub. A flag -u faz a amarração desse branch com seu remoto; assim, no futuro, você pode simplesmente digitar git push origin.

Volte ao navegador e acesse o fork do seu projeto (https://github.com/YourUser/FARMA) e você verá que seu novo branch está listado no topo com um conveniente botão “Compare & pull request”

![](https://snag.gy/J3q6LY.jpg)

Após isso você pode enviar um comentário sobre o seu pull request

![](https://d1ro8r1rbfn3jf.cloudfront.net/ms_22052/IdcqSQTxjQphPchITKgrtrSnrtJGQe/Comparing%2Bmaster...foo-bar%2B%25C2%25B7%2Bkevinburke%252Frequest%2B2015-08-30%2B17-37-30.png?Expires=1523120517&Signature=BodIpZZ8l7jF1rZa6Cs7mwPM04E79B-QyLtCpbBNpnNI5Qg00DZWhS~RRqOPFkBhs5ReiriM56NviG80DgUppn4S39VINbOw9d0Y0vpRATotADf5oy9vu2SqNC4-lKWWaSdv3pF66vuSfO2~OWLppiBnTtQ-3nUntF-h999LgLig5Q0yNw8gMAZM-jtZ0js0VgeXcEswDJQAetg9ZCA87eAqO84sV0XLeixi9s8LAkmXTC~On49VWnDiB2GXflLSwIyhwPCj5KJTUcu5KdTno41ReNAMX16J5azeTqMeATQUrlflTREh7lh32GSi4VVODLiMek4rb9MgH6MXGFI7QA__&Key-Pair-Id=APKAJHEJJBIZWFB73RSA)

Feito isso é só esperar o administrador do repositório de origem aceitar ou recusar, se recusado lembre-se de sempre chegar as mensagens que irão vir junto com a recusa, nelas sempre estarão presentes os motivos da recusa.