# Exemplo utilizando a biblioteca Jest
--------
## Instalação

As bibliotecas a serem utilizadas para testes no NodeJS são: _Jest_ e _Supertest_. Segue abaixo a instalação:

Instale Jest usando _yarn_:

```Shell
yarn add --dev jest
yarn add --dev supertest
```


Ou usando _npm_:
```Shell
npm install --save-dev jest
npm install --save-dev supertest
```

-------
## Codificação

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

O arquivo de teste _index.spec.js_ ficou da seguinte maneira:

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
-----

## Utilização e Testes

Os métodos utilizados são os listados abaixo:
* **Describe :** É um método da lib *Jest* que inicializa blocos de teste.
* **It :** É um método da lib *Jest*. Sua funcionalidade é inicializar testes unitários dentro dos blocos de teste. 
* **Request :** É um método da lib *supertest*. Utilizado para fazer requisições dentro do arquivo teste a fim de testar as respostas do nosso servidor.
* **Expect :** É um método da lib *Jest*. Verifica se os valores obtidos correspondem aos valores esperados.

Após implementado os arquivos testes desejados no seu projeto, execute o seguinte comando no seu terminal:

`npm test`
ou
`yarn test`

Se tudo ocorrer como o esperado, os resultados do seu teste será parecido com esse:
<br><br>
<p align="center">
  <img src="https://i.imgur.com/FzmETDD.jpeg">
</p>