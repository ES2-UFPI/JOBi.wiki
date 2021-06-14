# Exemplo utilizando a biblioteca Jest

## Instalação

As bibliotecas a serem utilizadas para testes no NodeJS são: 'Jest' e 'Supertest'. Segue abaixo a instalação:

Instale Jest usando _yarn_:

`yarn add --dev jest`
`yarn add --dev supertest`

Ou usando _npm_:

`npm install --save-dev jest`
`npm install --save-dev supertest`

## Utilização

O exemplo a seguir se faz utilizando uma aplicação básica com Express.

```
const express = require('express');
const app = express();

app.use(express.urlencoded({ extended: true }));
app.use(express.json())

app.get('/', (req, res) => {
    console.log('Passou');
    res.send({message: 'Testes'});
});

app.post('/users', (req, res) => {
    const {usuario, senha} = req.body;
    res.send({ usuario,
                 senha});
});

module.exports = app;
```





