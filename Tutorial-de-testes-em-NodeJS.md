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

```Javascript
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

No arquivo _package.json_, tem-se as seguintes alterações:

```Javascript
"scripts": {
    "start": "node index.js",
    "test": "jest"
  },
```

Arquivo _index.spec.js_

```Javascript
const request = require('supertest');
const app = require('./server');

describe('teste de rotas', () => {
    it('teste de get', async () => {
        const res = await request(app).get('/');
        expect(res.statusCode).toEqual(200);
        expect(res.body).toHaveProperty('message');
    })

    it('teste de post', async () => {
        const res = await request(app)
        .post('/users')
        .send({
            usuario: "Pedro",
            senha: "senha1234"
        })
        expect(res.statusCode).toEqual(200);
        expect(res.body).toHaveProperty('usuario');
    })
      
})
```


