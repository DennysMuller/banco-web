# Banco Web

Aplicação web educacional para treinamento e estudo de testes de software.
Ela fornece uma interface para login, transferências entre contas, consulta de
contas e listagem de transferências, consumindo a API Banco por meio de um
servidor BFF em Express.

## Tecnologias utilizadas

- Node.js
- Express
- Axios
- dotenv
- HTML, CSS e JavaScript
- Materialize CSS
- Mockoon CLI
- Cypress

## Arquitetura

O projeto é composto por três camadas executadas localmente:

1. **Frontend**: arquivos estáticos em `public/`.
2. **BFF**: aplicação Express em `app.js`, disponível em `http://localhost:4000`.
3. **API**: Banco API real ou mock criado com Mockoon em `http://localhost:3000`.

O BFF expõe os endpoints `/bff/login`, `/bff/transferencia`,
`/bff/transferencias` e `/bff/contas`, encaminhando as requisições para a API
Banco e armazenando o token de autenticação recebido no login.

## Pré-requisitos

- Node.js
- npm

## Instalação

1. Clone o repositório e acesse a pasta do projeto:

   ```bash
   git clone https://github.com/DennysMuller/banco-web.git
   cd banco-web
   ```

2. Instale as dependências:

   ```bash
   npm install
   ```

3. Configure o arquivo `.env` na raiz do projeto:

   ```env
   API_BASE_URL=http://localhost:3000
   PORT=4000
   ```

   - `API_BASE_URL`: endereço da API Banco ou do servidor mock.
   - `PORT`: porta em que o servidor Express será executado.

## Execução da aplicação

Em um terminal, inicie o mock da API:

```bash
npm run mock-server
```

Em outro terminal, inicie o BFF e o frontend:

```bash
npm run server
```

Depois, acesse `http://localhost:4000`.

Também é possível utilizar uma instância real da API REST Banco. Nesse caso,
defina `API_BASE_URL` no arquivo `.env` com o endereço dessa API. O repositório
de referência é [Banco API](https://github.com/juliodelimas/banco-api/).

## Funcionalidades

### Login

Autentica o usuário por meio do endpoint de login da API Banco.

Dados esperados no formulário:

- Usuário
- Senha

No mock fornecido no projeto, o acesso válido é:

- Usuário: `julio.lima`
- Senha: `123456`

O mock retorna HTTP `401` para credenciais inválidas.

### Realizar transferência

Permite enviar uma transferência informando:

- Conta de origem
- Conta de destino
- Valor
- Token de autorização para valores superiores a R$ 5.000,00

### Listagem de transferências

Lista as transferências realizadas com paginação.

### Consulta de contas

Lista as contas cadastradas disponíveis para transferência.

## Testes automatizados com Cypress

Os testes estão em `cypress/e2e/` e cobrem cenários de login válido e inválido.
O Cypress está configurado em `cypress.config.js` para:

- acessar `http://localhost:4000` por meio de `baseUrl`;
- chamar o mock em `http://localhost:3000` por meio da variável `apiUrl`;
- executar a suíte com uma tentativa de repetição no modo terminal;
- não gravar vídeos durante a execução.

Antes dos testes, mantenha o mock da API e o servidor do frontend em execução.

Para abrir o Cypress:

```bash
npm run cy:open
```

Para executar todos os testes em modo interativo com navegador visível:

```bash
npm run cy:headed
```

Para executar todos os testes em modo headless:

```bash
npm test
```

As opções `npm run cy:headless` e `npm run cy:headed` também estão disponíveis
como comandos específicos deste projeto.

### Arquivos de teste

| Arquivo | Objetivo |
| --- | --- |
| `login.cy.js` | Cenários básicos de login válido e inválido |
| `loginComFixtures.cy.js` | Login utilizando dados do fixture `credenciais.json` |
| `loginComHooks.cy.js` | Login válido e inválido com `beforeEach` para abrir a página |
| `loginComImagens.cy.js` | Cenários de login com captura de telas em diferentes etapas |

### Fixtures

Os arquivos em `cypress/fixtures/` fornecem dados reutilizáveis aos testes:

- `credenciais.json`: contém credenciais válidas e inválidas usadas pelo teste
  `loginComFixtures.cy.js`;
- `example.json`: arquivo de exemplo fornecido pelo Cypress; não é usado pelos
  testes atuais.

O Cypress consulta o fixture por meio de `cy.fixture('credenciais')`.

### Capturas de tela

O arquivo `loginComImagens.cy.js` cria capturas em pontos como antes e depois
do preenchimento dos campos, após o clique no botão Entrar e após a mensagem
de erro. As imagens geradas ficam em `cypress/screenshots/`.

## Estrutura do projeto

```text
├── cypress
│   ├── e2e
│   │   ├── login.cy.js
│   │   ├── loginComFixtures.cy.js
│   │   ├── loginComHooks.cy.js
│   │   └── loginComImagens.cy.js
│   └── fixtures
│       ├── credenciais.json
│       └── example.json
├── mocks
│   └── banco-api.json
├── public
│   ├── css
│   │   └── styles.css
│   ├── js
│   │   ├── setup.js
│   │   ├── login.js
│   │   ├── transferencia.js
│   │   └── contas.js
│   └── index.html
├── app.js
├── cypress.config.js
├── package.json
├── .env
└── README.md
```

## Autor

Desenvolvido por **Júlio de Lima** para treinamentos de teste de software.

## Licença

Este projeto é licenciado sob a Licença ISC.
