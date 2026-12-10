# ErpCompany - Projeto de Avaliação de Angular : 
Aluno: Isaias Luiz Furtado Santos
E-mail: isaias.santos@al.infnet.edu.br
Professor: Kennedy Carvalho

git: https://github.com/IsaiasInfnet/erp_angular.git

Escola: Faculdade Infnet

Último Bloco do curso de Pós MIT Desenvolvimento Mobile	 
*Como finalização da Pós, houve a substituição da última matéria para:
Engenharia Front-end com Typescript e Angular [26E4-26E4]

Classe	: PGLLMO01C0-24-L1

Este projeto foi gerado utilizando o [Angular CLI](https://github.com/angular/angular-cli), versão 21.2.30.
## Configuração do Firebase
A aplicação utiliza o Firebase Web SDK, Firestore, Firebase Authentication (e-mail/senha)
e Cloud Storage para o armazenamento de imagens PNG enviadas. Antes de executar a aplicação conectada:

1. Criei o projeto no Firebase e registrei aplicativo Web.
2. Habilitei a opção E-mail/Senha em **Authentication**, criei um banco de dados Firestore e um bucket no Storage.
3. Copiei a configuração do aplicativo Web para o arquivo `src/environments/environment.ts`. que
   são identificadores públicos; 

A aplicação grava registros nas coleções `erp_clientes`, `erp_produtos`, `erp_pedidos`, `erp_itens_pedido`,
`erp_workflow_pedidos` e `erp_usuarios`. IDs numéricos de registros são alocados por meio de transações na
coleção `erp_sequences`, evitando colisões entre clientes simultâneos. 
Aprovações no fluxo de trabalho (workflow) reservam o estoque de produtos e a conclusão de um pedido abate a quantidade reservada. 

<<<<<<< HEAD
The app writes records to `erp_clientes`, `erp_produtos`, `erp_pedidos`, `erp_itens_pedido`,
`erp_workflow_pedidos`, and `erp_usuarios`. Numeric record IDs are allocated with transactions in
`erp_sequences` to avoid collisions between concurrent clients. Workflow approvals reserve product
stock, and order completion deducts the reserved quantity. Uploaded images go to Cloud Storage
rather than Firestore. Passwords are handled only by Firebase Authentication and are never written
to `erp_usuarios`; profile documents use the Firebase Auth UID as their document ID.

The order billing page is a review screen only. Fiscal issuance and marking an order as invoiced
remain unavailable until a fiscal provider is configured.

Firestore rules allow the selected policy of authenticated ERP users sharing business data.
Each user can access only their own profile document. Review the rules before deployment if the
organization's access policy changes.

## Decisões técnicas e boas práticas

- **Componentes standalone e rotas lazy:** reduzem acoplamento e carregam cada tela sob demanda.
- **Signals, RxJS e injeção de dependência:** mantêm a UI reativa e isolam serviços para facilitar testes.
- **Firestore com transações:** gera IDs sem colisões em cadastros simultâneos; imagens ficam no Storage.
- **HttpClient com `provideHttpClient(withFetch())`:** usa a integração HTTP do Angular e oferece suporte a SSR.
- **IA como apoio:** sugestões são verificadas contra código e testes; IA pode errar e não substitui revisão humana.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
=======
Imagens enviadas são armazenadas no Cloud Storage, e não no Firestore. As senhas são gerenciadas exclusivamente pelo Firebase Authentication
e nunca são gravadas na coleção `erp_usuarios`; os documentos de perfil utilizam o UID do Firebase Auth como seu identificador de documento.
>>>>>>> 632495b (Revise README with updated project details and Firebase info)
