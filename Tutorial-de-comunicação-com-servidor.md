# Comunicação com o Servidor
## Google Platform
O Google Platform é um serviço disponibilizado pelo Google que permite a utilização de maquinas virtuais para hospedar serviços em forma de nuvem. Aqui vamos utilizar o Google Platform para hospedar tanto o banco de dados como a aplicação. Para a utilização do serviço é preciso, primeiro, fazer um cadastro utilizando uma conta Google.
<br>
<br>
Uma vez logado o usuário deve clicar em _Menu principal -> Compute Engine -> Instancias de VM_, ele será direcionado a uma pagina onde poderá criar sua primeira máquina virtual. A maquina escolhida para a hospedagem do JOBi possui 4 gb de RAM e o sistema operacional Ubuntu. Na página de Instancias de VM é possivel acessar informações de IP da maquina, além de controlar sua utilização.
## Acesso a maquina por chave ssh
Esse tutorial ensina como gerar chaves ssh apenas em distribuições Linux. A melhor forma de acessar uma maquina virtual de forma remota é utilizando uma chave ssh, essa chave deve ser gerada na maquina do usuário, possibilitando o acesso ao IP externo gerado na maquina criada no sistema do Google Platform.
<br>
<br>
Para isso o usuário deve primeiro ligar a maquina que foi criada abrindo o menu que fica ao lado da maquina e selecionando  a opção _Iniciar_. Após iniciar a maquina o usuário deve abrir um terminal na sua maquina pessoal e digitar o comando `ssh-keygen -f ~/;ssh/nome-da-chave -t rsa -b 4096`, uma senha será solicitada mas não é estritamente necessária. Esse comando irá gerar a chave ssh que será utilizada.
Uma vez gerada a chave o próximo passo é exibir a chave no terminal, para isso é preciso encontrar o endereço exato da chave ssh, isso pode ser feito com o comando `_ls ~/.ssh/nome-da-chave*`, esse comando dever exibir dois endereços um de um arquivo com o nome da chave e outro com o mesmo nome mas com a extensão ".pub", esse ultimo será o arquivo que usaremos para exibir a chave. Após copiar o endereço do arquivo ".pub" pode-se finalmente imprimir a a chave criada com o comando `_cat endereço-copiado_`. 
## Acessando a maquina virtual
Uma vez com a chave ssh em mãos devemos registrar a chave na maquina virtual, para isso, primeiro devemos voltar ao site do Google Platform, onde buscaremos no menu principal a opção _Metadados_, ela levará a uma pagina com a opção _SSH_, ao clicar nessa opção o usuário verá uma caixa de texto onde deverá colar a chave ssh exibida no terminal. Após colar a chave o nome do usuário será gerado ao lado da chave. Esse nome será usado posteriormente na hora de conectar as duas maquinas. 
<br>
<br>
Após o registro da chave o usuário poderá finalmente acessar maquina virtual. Sempre que for acessar a maquina o suário deverá, primeiro se certificar de que ela está ligada, depois disso ele irá copiar o ip externo da maquina exibido na pagina _Instancias de VM_ no Google Platform, ele deve então abrir um terminal em sua maquina e digitar o comando `ssh nome-do-usuario@ip-externo`. O usuário poderá então perceber que o seu nome de usuário no terminal mudou para o da maquina virtual, isso significa que aquele terminal agora corresponde ao da maquina virtual e que os comandos digitados ali irão executar na nova maquina.
## Enviando arquivos para o servidor
A transferência de códigos para a maquina virtual sera feita através do Git, primeiro vamos criar um diretório na maquina virtual com o comando `mkdir nome-da-pasta`, sessa pasta iremos inicializar o git com comando `git init`. Depois devemos copiar o endereço do repositório do GitHub que contem o código que queremos copiar para usa-lo no comando ` git remote add nome-do-repositorio endereço-do-repositorio`. 
<br>
<br>
Finalmente iremos fazer o pull desse repositório com o comando `git pul nome-do-repositorio nome-da-branch`. O codigo deve ter sido copiado para o diretório criado na maquina virtual.
## Instalando o Nodejs na maquina virtual
O processo de instalação do nodejs na maquina virtual é o mesmo para as outras maquinas Linux. Ela pode ser feita digitando os comandos `sudo apt update`, `sudo apt install nodejs` e `sudo apt install npm`. Para saber se o node foi de fato instalado deve-se digitar o comando `nodejs -v`, ele deverá retornar a versão do nodejs instalado na maquina. 
<br>
<br>
Os projetos criados usando a tecnologia Nodejs não levam sua pasta _node_modules_ para o Git, isso significa que só baixar os arquivos do diretório não será suficiente para executá-los na maquina, para isso o usuário deverá executar o comando `npm i` no diretório que contém o projeto, esse comando irá instalar todos os pacotes necessários para sua execução.

Assista [aqui](https://drive.google.com/file/d/14Pj3Z0X5Zdn4Zob2Ep218YzQJ61FmsX2/view?usp=sharing) um tutorial mostrando uma conexão com o Google Platform
