# Tecnologias Utilizadas

O NeoConsumo será desenvolvido utilizando tecnologias voltadas à criação de uma aplicação web responsiva, organizada e de fácil manutenção.

## Front-end

### JavaScript

O JavaScript será utilizado no desenvolvimento do front-end da aplicação, sendo responsável pela interação entre o usuário e a interface.

Principais utilizações:

- Manipulação dos elementos da página;
- Validação dos dados informados pelo usuário;
- Aplicação dos filtros de localidade e período;
- Comunicação com a API do back-end;
- Atualização dos dados sem recarregar a página;
- Exibição de gráficos e indicadores;
- Apresentação de mensagens de carregamento e erro.

### HTML5

O HTML5 será utilizado para estruturar as páginas da aplicação, incluindo:

- Cabeçalho e menu de navegação;
- Formulários e filtros;
- Seções de gráficos;
- Indicadores de consumo;
- Textos informativos;
- Rodapé;
- Elementos de acessibilidade.

### CSS3

O CSS3 será responsável pela aparência e pela organização visual da aplicação.

Será utilizado para:

- Definir cores, fontes e espaçamentos;
- Organizar os componentes da interface;
- Criar uma identidade visual para o NeoConsumo;
- Adaptar as páginas para diferentes tamanhos de tela;
- Melhorar a legibilidade das informações.

### Bootstrap

O Bootstrap será utilizado para auxiliar na criação de uma interface responsiva e padronizada.

Principais utilizações:

- Sistema de grade responsiva;
- Botões;
- Formulários;
- Menus;
- Cards;
- Alertas;
- Modais;
- Tabelas.

### Chart.js

O Chart.js será utilizado para representar visualmente os dados de consumo de energia.

Tipos de gráficos previstos:

- Gráfico de linhas para o histórico de consumo;
- Gráfico de barras para comparação entre períodos;
- Gráfico de barras para comparação entre localidades;
- Indicadores visuais de aumento ou redução do consumo.

---

## Back-end

### Node.js

O Node.js será utilizado para executar o back-end da aplicação.

O back-end será responsável por:

- Receber as requisições do front-end;
- Aplicar as regras de negócio;
- Consultar e registrar informações no banco de dados;
- Validar os dados recebidos;
- Executar cálculos e comparações;
- Retornar respostas para o front-end;
- Tratar erros da aplicação.

### Express

O Express será utilizado junto ao Node.js para facilitar a criação da API do NeoConsumo.

Principais utilizações:

- Definição das rotas da API;
- Recebimento de requisições HTTP;
- Envio de respostas em formato JSON;
- Organização dos controladores;
- Aplicação de middlewares;
- Tratamento centralizado de erros.

Exemplos de rotas previstas:

- `GET /api/localidades`
- `GET /api/consumos`
- `GET /api/consumos/historico`
- `GET /api/consumos/comparacao`
- `GET /api/indicadores`
- `GET /api/orientacoes`

---

## Banco de dados

### PostgreSQL

O PostgreSQL será utilizado para armazenar as informações necessárias ao funcionamento da aplicação.

Dados previstos:

- Localidades;
- Regiões;
- Registros de consumo;
- Períodos de referência;
- Fontes dos dados;
- Datas de atualização;
- Orientações de consumo consciente.

O banco de dados deverá evitar o armazenamento desnecessário de informações pessoais. Os dados territoriais e de consumo deverão ser públicos, autorizados, agregados ou anonimizados.

---

## Prototipação

### Figma

O Figma será utilizado para criar os protótipos das telas antes da implementação.

Serão produzidos protótipos de:

- Página inicial;
- Tela de consulta;
- Filtros de localidade e período;
- Painel de indicadores;
- Gráficos;
- Comparações;
- Mensagens de erro e ausência de dados;
- Versão para dispositivos móveis.

---

## Desenvolvimento

### Visual Studio Code

O Visual Studio Code será utilizado como editor de código principal da equipe.

O editor será usado para:

- Desenvolver o front-end;
- Desenvolver o back-end;
- Organizar os arquivos;
- Executar comandos do projeto;
- Realizar depuração;
- Integrar o projeto com o Git.

---

## Versionamento e colaboração

### Git

O Git será utilizado para controlar as alterações realizadas no código-fonte.

A equipe utilizará branches separadas para cada funcionalidade, como:

- `feature/rf-01-selecionar-localidade`
- `feature/rf-02-consultar-consumo`
- `feature/graficos`
- `feature/filtros`
- `fix/correcao-calculo`

### GitHub

O GitHub será utilizado para:

- Armazenar o código-fonte;
- Controlar as versões;
- Criar branches;
- Abrir Pull Requests;
- Revisar alterações;
- Registrar problemas por meio de Issues;
- Documentar o projeto;
- Gerenciar o trabalho da equipe.

### GitHub Projects

O GitHub Projects será utilizado para organizar as atividades da equipe em um quadro Kanban.

Etapas do fluxo:

1. Backlog;
2. Ready;
3. In Progress;
4. In Review;
5. Done.

### GitHub Wiki

A GitHub Wiki será utilizada para centralizar a documentação do NeoConsumo, incluindo:

[![Minhas Habilidades](https://skillicons.dev/icons?i=git,github,python,php,docker,spotify,linux,windows,discord,github,instagram,git,figma,gmail,javascript,stackoverflow,java,redhat,c#)](https://skillicons.dev)

- Visão geral;
- Objetivos;
- Escopo;
- Requisitos;
- Arquitetura;
- Tecnologias;
- Instalação;
- Testes;
- Limitações e riscos;
- Histórico de versões.

---

## Testes de API

### Postman

O Postman será utilizado para realizar testes manuais na API.

Os testes deverão verificar:

- Retorno das localidades;
- Consulta por período;
- Consulta por localidade;
- Formato das respostas em JSON;
- Códigos de status HTTP;
- Tratamento de filtros inválidos;
- Resposta quando não houver dados;
- Tratamento de erros internos.

---

## Hospedagem

### Vercel

A Vercel será utilizada para hospedar e publicar o front-end do NeoConsumo.

### Render

O Render será utilizado para hospedar o back-end desenvolvido com Node.js e Express.

As configurações sensíveis, como endereço do banco de dados e credenciais, deverão ser armazenadas em variáveis de ambiente e não poderão ser publicadas no repositório.

---

## Resumo das tecnologias

| Área | Tecnologia |
|---|---|
| Estrutura das páginas | HTML5 |
| Estilização | CSS3 e Bootstrap |
| Front-end | JavaScript |
| Gráficos | Chart.js |
| Back-end | Node.js e Express |
| Banco de dados | PostgreSQL |
| Prototipação | Figma |
| Editor de código | Visual Studio Code |
| Controle de versão | Git |
| Repositório | GitHub |
| Gerenciamento | GitHub Projects |
| Documentação | GitHub Wiki |
| Testes da API | Postman |
| Hospedagem do front-end | Vercel |
| Hospedagem do back-end | Render |