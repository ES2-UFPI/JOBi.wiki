# Iteração 1
## Informações do Sprint
| Tópicos  |  Informações  |
| ------------------- | ------------------- |
|  Data de Início |  17/05/2021 |
|  Data de Término |  31/05/2021 |
|  Total de Pontos |  27 pontos |
|  Duração |  15 dias |

## História do Sprint
| Casos de Uso |  Tarefa  | Pontos |  Issues |Responsável | Finalizada |
| ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
|  Cadastro de usuários |  Cadastrar usuário | 6 | [#1](https://github.com/ES2-UFPI/JOBi/issues/1), [#19](https://github.com/ES2-UFPI/JOBi/issues/19), [#2](https://github.com/ES2-UFPI/JOBi/issues/2), [#3](https://github.com/ES2-UFPI/JOBi/issues/3), [#24](https://github.com/ES2-UFPI/JOBi/issues/24), [#13](https://github.com/ES2-UFPI/JOBi/issues/13)  | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [X] Sim </li></ul> |
|  Cadastro de usuários |  Cadastro de prestador | 3 | [#16](https://github.com/ES2-UFPI/JOBi/issues/16), [#4](https://github.com/ES2-UFPI/JOBi/issues/4), [#21](https://github.com/ES2-UFPI/JOBi/issues/21)  | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [X] Sim </li></ul> |
|  Cadastro de usuários |  Cadastro de contratante | 2 | [#16](https://github.com/ES2-UFPI/JOBi/issues/16), [#28](https://github.com/ES2-UFPI/JOBi/issues/28), [#5](https://github.com/ES2-UFPI/JOBi/issues/5) | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [X] Sim </li></ul> |
|  Troca de mensagens |  Chat | 16 | [#6](https://github.com/ES2-UFPI/JOBi/issues/6), [#7](https://github.com/ES2-UFPI/JOBi/issues/7), [#10](https://github.com/ES2-UFPI/JOBi/issues/10)  | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [ ] Sim </li></ul> |

## Sprint Review
### Atividades planejadas
1. Criar o ambiente do banco no Google Cloud Platform.
2. Criar implementação do banco para persistência de dados.
3. Fazer cadastro de usuários: prestador de serviços e contratantes na API.
4. Criar rotas de API, para serem chamadas no frontend.
5. Implementar tecnologia de protocolo websocket, para criação da lógica do chat na API.
6. Criar eventos de troca de mensagens na API.
7. Conexão API e frontend.
8. Criar e estilizar página de login.
9. Criar e estilizar página de cadastro.
10. Armazenar dados do usuário logado no frontend.
11. Implementar o chat no frontend.
### Implementado
Todas as atividades exceto a atividade 11 e corrigir alguns bugs relacionado ao cadastro de prestadores pelo frontend.

## Sprint Retrospective
### Problemas
* Ainda não é possível testar a lógica do chat no frontend.
* Ainda há alguns bugs relacionados ao cadastro de prestadores.
* Falta de sincronia entre desenvolvimento backend e frontend.
### Ações
* Fundamentar a parte visual e lógica de chat no frontend.
* Corrigir o cadastro de prestador, e outros possíveis bugs na API.
* Dividir melhor as tarefas entre os integrantes.
### Avaliação
* [Avaliação da Sprint 1](https://docs.google.com/spreadsheets/d/1xmZdxxI_Oex8kGRE5h27G58G2QFFwHPWJ--xGCcYje8/edit#gid=0)


# Iteração 2
## Informações do Sprint
| Tópicos  |  Informações  |
| ------------------- | ------------------- |
|  Data de Início |  14/06/2021 |
|  Data de Término |  28/06/2021 |
|  Total de Pontos |  73 pontos |
|  Duração |  15 dias |

## História do Sprint
| Casos de Uso |  Tarefa  | Pontos |  Issues |Responsável | Finalizada |
| ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
|  Cadastro de vagas de serviço |  Cadastrar vagas de serviços | 17 | [#43](https://github.com/ES2-UFPI/JOBi/issues/43), [#44](https://github.com/ES2-UFPI/JOBi/issues/44), [#45](https://github.com/ES2-UFPI/JOBi/issues/45), [#48](https://github.com/ES2-UFPI/JOBi/issues/48)  | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [X] Sim </li></ul> |
|  Listagem de vagas de serviços |  Visualizar vagas disponíveis ao prestador | 26 | [#46](https://github.com/ES2-UFPI/JOBi/issues/46), [#47](https://github.com/ES2-UFPI/JOBi/issues/47), [#52](https://github.com/ES2-UFPI/JOBi/issues/52) | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [ ] Sim </li></ul> |
|  Troca de mensagens |  Chat | 30 | [#49](https://github.com/ES2-UFPI/JOBi/issues/49), [#50](https://github.com/ES2-UFPI/JOBi/issues/50), [#51](https://github.com/ES2-UFPI/JOBi/issues/51) | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [X] Sim </li></ul> |

## Sprint Review
### Atividades planejadas
1. Adicionar categorias no banco dos prestadores
2. Adicionar currículo no banco dos prestadores
3. Cadastro de vagas no backend.
4. Home dos prestadores no frontend.
5. Home dos contratantes no frontend.
6. Relação vaga e usuário no backend.
7. Criar página de chat (relação prestador no frontend).
8. Criar página de chat (relação contratante no frontend)
9. Conexão de chat (backend e frontend).
10. Criar barra de navegação do home no frontend
11. Implementar vagas no frontend.
### Implementado
Todas foram implementadas, com exceção do sistema de vagas no frontend que permaneceu imcompleta.
## Sprint Retrospective
### Problemas
* ---
### Ações
* ---
### Avaliação
* [Avaliação da Sprint 2](https://docs.google.com/spreadsheets/d/1OFRFqJIKlrxb6wMYmJd6PO2bEbgshhVpcBCrvY5xC-w/edit)
* ---
# Iteração 3
## Informações do Sprint
| Tópicos  |  Informações  |
| ------------------- | ------------------- |
|  Data de Início |  05/07/2021 |
|  Data de Término | 19/06/2021 |
|  Total de Pontos |  73 pontos |
|  Duração |  14 dias |

## História do Sprint
| Casos de Uso |  Tarefa  | Pontos |  Issues |Responsável | Finalizada |
| ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
|  Cadastro de vagas de serviço |  Cadastrar vagas de serviços | 17 | [#43](https://github.com/ES2-UFPI/JOBi/issues/43), [#44](https://github.com/ES2-UFPI/JOBi/issues/44), [#45](https://github.com/ES2-UFPI/JOBi/issues/45), [#48](https://github.com/ES2-UFPI/JOBi/issues/48)  | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [X] Sim </li></ul> |
|  Listagem de vagas de serviços |  Visualizar vagas disponíveis ao prestador | 26 | [#46](https://github.com/ES2-UFPI/JOBi/issues/46), [#47](https://github.com/ES2-UFPI/JOBi/issues/47), [#52](https://github.com/ES2-UFPI/JOBi/issues/52) | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [ ] Sim </li></ul> |
|  Troca de mensagens |  Chat | 30 | [#49](https://github.com/ES2-UFPI/JOBi/issues/49), [#50](https://github.com/ES2-UFPI/JOBi/issues/50), [#51](https://github.com/ES2-UFPI/JOBi/issues/51) | Pedro e Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))<br> Manassés e Mizael([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) | <ul><li>- [X] Sim </li></ul> |

## Sprint Review
### Atividades planejadas
1.
2.
3.
4.
5.

### Implementado

## Sprint Retrospective
### Problemas
* ---
### Ações
* ---
### Avaliação
* Avaliação da Sprint 3






