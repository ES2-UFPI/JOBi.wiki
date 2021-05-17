# Como Iniciar um Projeto

Neste tutorial, vamos entender como iniciar um projeto utilizando o Node.js e Express adequadamente.

## Iniciando um projeto

Primeiro, abra o seu Terminal na Pasta do seu projeto. Se você usa o Visual Studio Code, você pode abrir um terminal no próprio editor. Tendo feito isso, siga os seguintes comandos para iniciar um projeto:

`npm init`

Este comando vai criar o arquivo package.json, que é onde está toda a configuração do seu projeto, includindo, nome, versão, descrição, scripts a serem executados, licença, etc. Após executar o comando, o npm vai perguntar algumas informações básicas para montar o package.json. São elas:
* **package name**: Nome do projeto. (Padrão: nome da pasta onde o comando foi executado)
* **version**: Versão do projeto. (Padrão: 1.0.0)
* **description**: Uma descrição para o projeto.
* **entry point**: Arquivo padrão que será utilizado para executar a aplicação. (Padrão: index.js)
* **test command**: Comando para executar os testes da aplicação.
* **git repository**: URL do repositório git onde o código-fonte da aplicação será armazenado.
* **keyword**: Palavras-chave relevantes para ajudar as pessoas a encontrarem o seu projeto.
* **author**: Autor do projeto.
* **license**: Tipo de licença do projeto. (Padrão: ISC)

Após responder essas perguntas, e para confirmar a criação do arquivo é só reponder _yes_.

## Instalando o Express

Havendo feito isso, agora instalamos o Express no nosso projeto. Para isso, execute o comando:

`npm install express --save`

Note que após a instalação do Express, aparecerá a pasta _node_modules_ na pasta do seu projeto, nele estão os módulos que podemos utilizar.

## Primeiras linhas de código

Agora, criemos um arquivo com o nome _app.js_ , esse arquivo vão conter nossas primeiras linhas de código.

Na primeira linha de código, fazemos a importação do Express da seguinte maneira:

`const express = require('express')`

Assim, será possível a utilização dos módulos disponíveis no framework. Após isso, declararemos um objeto do tipo Express:

`const app = express()`

Agora vamos declarar uma constante correspondente a nossa porta local, por onde acessaremos localmente a nossa página.

`const port = 1313`

Tendo feito isso, agora faremos a parte responsável por responder a requisição de página.

`app.get('/', (req, res) => {`
  `res.send('Hello World!')`
`})`

Nos resta, agora, fazer a parte de reposta da requisição, a parte que vai ficar ouvindo na porta 1313 por conexões:

`app.listen(port, () => {`
  `console.log(Exemplo de app ouvindo em http://localhost:${port})`
`})`

E pronto. Agora no seu terminal digite:

`node app.js`

e no seu navegador acesse: http://localhost:1313

Sua pagina deve exibir o texto: Hello World!

e prontinho!

## Utilização

* [Tutorial em vídeo](https://drive.google.com/file/d/1G18OnPxziyeThrv5FOp3oTj6dKtKHBne/view?usp=sharing)