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

Armazenamento e gerenciamento de dados
O aplicativo grava registros nas coleções erp_clientes, erp_produtos, erp_pedidos, erp_itens_pedido, erp_workflow_pedidos e erp_usuarios.

Os IDs numéricos dos registros são gerados por meio de transações na coleção erp_sequences, evitando conflitos entre clientes que realizam operações simultaneamente.

As aprovações do fluxo de trabalho (workflow) reservam o estoque dos produtos, e a conclusão do pedido efetua a baixa da quantidade reservada.

As imagens enviadas são armazenadas no Cloud Storage, e não no Firestore.

As senhas são gerenciadas exclusivamente pelo Firebase Authentication e nunca são gravadas na coleção erp_usuarios. Os documentos de perfil utilizam o UID do Firebase Authentication como identificador do documento.
Faturamento de pedidos
A página de faturamento dos pedidos funciona exclusivamente como uma tela de conferência e revisão.

A emissão fiscal e a marcação de um pedido como faturado permanecem indisponíveis até que um provedor de serviços fiscais seja configurado.
Regras de segurança do Firestore
As regras do Firestore permitem a política selecionada, na qual os usuários autenticados do ERP compartilham os dados comerciais.

Cada usuário pode acessar somente seu próprio documento de perfil.

Revise as regras antes da implantação caso a política de acesso da organização seja alterada.
Decisões técnicas e boas práticas
- Componentes standalone e rotas lazy: reduzem o acoplamento entre componentes e permitem carregar cada tela sob demanda.
- Signals, RxJS e injeção de dependência: mantêm a interface do usuário reativa e isolam os serviços, facilitando a realização de testes.
- Firestore com transações: gera IDs sem colisões em operações de cadastro simultâneas; as imagens são armazenadas no Storage.
- HttpClient com provideHttpClient(withFetch()): utiliza a integração HTTP do Angular e oferece suporte ao SSR (renderização no lado do servidor).
- IA como ferramenta de apoio: as sugestões são verificadas com base no código e nos testes. A inteligência artificial pode cometer erros e não substitui a revisão humana.

=======

Imagens enviadas são armazenadas no Cloud Storage, e não no Firestore. As senhas são gerenciadas exclusivamente pelo Firebase Authentication
e nunca são gravadas na coleção `erp_usuarios`; os documentos de perfil utilizam o UID do Firebase Auth como seu identificador de documento.

