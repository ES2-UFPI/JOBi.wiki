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
Todas foram implementadas, com exceção do sistema de vagas no frontend que permaneceu incompleta.
## Sprint Retrospective
### Problemas
* Conexão incompleta no sistema de vagas entre backend e frontend.
* Dificuldade com certas estilizações no frontend.
### Ações
* Distribuir uma melhor divisão entre issues de implementação de funções, e estilização no frontend.
* Focar mais no desenvolvimento com todo o time participando do frontend, e buscar métodos de estilização.
### Avaliação
* [Avaliação da Sprint 2](https://docs.google.com/spreadsheets/d/1OFRFqJIKlrxb6wMYmJd6PO2bEbgshhVpcBCrvY5xC-w/edit)
# Iteração 3
## Informações do Sprint
| Tópicos  |  Informações  |
| ------------------- | ------------------- |
|  Data de Início |  05/07/2021 |
|  Data de Término | 19/06/2021 |
|  Total de Pontos | 69 pontos |
|  Duração |  14 dias |

## História do Sprint
| Casos de Uso |  Tarefa  | Pontos |  Issues |Responsável | Finalizada |
| ------------------- | ------------------- | ------------------- | ------------------- | ------------------- | ------------------- |
|  Cadastro de vagas de serviço |  Cadastrar vagas de serviços | 6 | [#83](https://github.com/ES2-UFPI/JOBi/issues/83) , [#84](https://github.com/ES2-UFPI/JOBi/issues/84)| Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) e Naum ([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [x] Sim </li></ul>|
|  Listagem de vagas de serviços |  Visualizar vagas disponíveis ao prestador| 10 | [#66](https://github.com/ES2-UFPI/JOBi/issues/66)| Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) e Naum ([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))| <ul><li>- [x] Sim </li></ul> |
|  Listagem de vagas de serviços |  Candidatar-se a vaga de serviços | 5 |[#87](https://github.com/ES2-UFPI/JOBi/issues/87), [#86](https://github.com/ES2-UFPI/JOBi/issues/86) | Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)), Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [x] Sim </li></ul> |
|  Listagem de vagas de serviços |  Listar vagas que se candidatou | 4 | [#88](https://github.com/ES2-UFPI/JOBi/issues/88)| | <ul><li>- [ ] Sim </li></ul> |
|  Listagem de vagas de serviços | Listar vagas cadastradas |5|[#89](https://github.com/ES2-UFPI/JOBi/issues/89), [#103](https://github.com/ES2-UFPI/JOBi/issues/103) |Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) , Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) | <ul><li>- [x] Sim </li></ul> |
| Seleção de candidato | Contratar candidato |9 |[#92](https://github.com/ES2-UFPI/JOBi/issues/92), [#93](https://github.com/ES2-UFPI/JOBi/issues/93) | |<ul><li>- [ ] Sim </li></ul> |
| Notificações | Notificar alterações na vaga | 18 |[#96](https://github.com/ES2-UFPI/JOBi/issues/96) , [#95](https://github.com/ES2-UFPI/JOBi/issues/95)| Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)) , Naum([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend))| <ul><li>- [x] Sim </li></ul> |
| Troca de mensagens | Integrar chat com candidatos | 4 |[#85](https://github.com/ES2-UFPI/JOBi/issues/85) | Mizael, Manassés e Pedro([Frontend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3AFrontend)), Naum ([Backend](https://github.com/ES2-UFPI/JOBi/issues?q=is%3Aissue+is%3Aopen+label%3ABackend)) |<ul><li>- [x] Sim </li></ul> |

## Sprint Review
### Atividades planejadas
1. Fazer estilização página de cadastro de vaga no frontend
2. Fazer lógica de cadastro de vaga no frontend
3. Implementar vagas no frontend
4. Implementar relação de candidatos no backend
5. Implementar função de se candidatar a vaga no frontend
6. Implementar listagem de vagas do prestador se candidatou no frontend
7. Fazer estilização da página de vagas de prestador se candidatou no frontend
8. Implementar listagem de vagas do contratante no frontend
9. Fazer estilização da página de vagas do contratante no frontend
0. Lógica de listar candidatos de uma vaga no frontend
10. Estilização de página de listagem de candidatos no frontend
11. Implementar lógica de contratação de candidato no backend
12. Implementar aprovação de candidato no frontend
13. Implementar lógica de alteração de vaga no backend
14. Implementar lógica de notificações de vaga no backend
15. Implementar notificações de alterações em uma vaga no frontend
16. Permitir interação candidato-prestador aprovado através do chat no frontend

### Implementado
Todas a atividades planejadas foram feitas, com exceção das atividades de listar vagas de um candidato, e a aprovação de um candidato para uma vaga.

## Sprint Retrospective
### Problemas
* Alguns problemas de estilização nas páginas.
* Problemas em subscrever códigos no github (solução de conflitos)
* Implementação de testes do Github Actions.

### Ações
* Mudar o desenvolvimento frontend para usar alguma tecnologia que ajude na estilização.
* Mais atenção ao resolver conflitos.
* Verificar um modo de se conectar com o banco através do ambiente do Github Actions.
### Avaliação
* [Avaliação da Sprint 3](https://docs.google.com/spreadsheets/d/1NjmFNdmn87oRqaEMGFTavEcKUE2C-c5yv7wHNMa3_s4/edit?usp=sharing)





