**# ## ### ###  ### **Características****

**# ## ### Pagamento API REST formas de Pagamento cartão ou boleto, Spring Boot REST API. Um  pequeno sistema de formas de pagamento que pode ser mantido por um banco de dados central e acessado por outros subsistemas utilizando uma api disponibilizada pelo módulo pagamento. **

**# ## ### ### **Como  Utilizar a Api****

**# ## ### **l### ink para acesso a documentação da api:** **

**# ## ### ###  https://api-projetopagamento.herokuapp.com/swagger-ui.html**

**# ## ### **link para acesso ao sistema web:** **

**# ## ### https://api-projetopagamento.herokuapp.com/**

**# ## ###  Api disponibilizada  para os demais módulos que irão consumir do módulo pagamento.**

**# ## ### **usuario-json: Usuario Json **,   para cadastrar um novo usuário, usuário acessar o sistema, e detalhes do usuário pelo email.**

**# ## ### **pagamento-json :  Pagamento Json **,  para retornar todos os pagamentos feitos pelo usuário, retornar o pagamento pelo id do pagamento e salvar compra escolhendo uma das formas de pagamento Boleto ou Cartão.**

**# ## ### **Em usuario-json : Usuario Json ****

**# ## ### O usuário poderá criar um novo usuário , se cadastrar no banco.  Passando as credenciais de nome, email, senha.**

**# ## ### O usuário poderá logar no sistema passando seu email e senha passados para fazer seu cadastro.**

**# ## ### Ao fazer login  se as credenciais forem enviadas corretamente ele gerará um token para a autenticação do usuário para ter acesso aos demais serviços do sistema. **

**# ## ### Se as credenciais forem passadas corretamente,retornará  a resposta 200 com o token gerado.**
**# ## ### Se as credenciais forem passadas incorretas retornará a resposta de erro 404.**


**# ## ### Com o usuário autenticado  o token é gerado e o usuário poderá fazer uma compra em **pagamento-json : Pagamento Json **, o usuário precisa obrigatoriamente passar a origin o destino de onde está vindo a requisição e a autenticação que foi gerada ao fazer login em seguida informará os dados para fazer o pagamento.**

**# ## ### Importante lembrar que na autenticação sempre será passada a palavra Bearer + o token gerado para ter acesso ao salvar compra ou outras funcionalidades do sistema.**


**# ## ### Exemplo escrito:**

**# ## ### Login**

**# ## ### {**

**# ## ###  "email":"joao@gmail.com",**
**# ## ###   "senha":"12345"**

**# ## ### }**

**# ## ### Escolher Formas de Pagamento:**

**# ## ### **Boleto****
**# ## ### **origin****
**# ## ###  http://localhost:8080/**
**# ## ### **Pagamento** **

**# ## ###                              {**
**# ## ###                                  **
**# ## ###                                  "cartao":null,  **
**# ## ###                                  "boleto":{**
**# ## ### 	                         "numeroBoleto":"string",**
**# ## ### 	                         "dataCompra":"",**
**# ## ### 	                         "dataVencimento":""**
**# ## ###                                       },**
**# ## ### 	                         "valor":"1000.0",**
**# ## ### 	                         "quantidade":"1",**
**# ## ### 	                         "tipoPagamento":"BOLETO",**
**# ## ### 	                         "usuario":{**
**# ## ###    	                         "email":"joao@gmail.com"**
**# ## ### 	                           }**
**# ## ###                              }**


**# ## ### Authorization**
**# ## ### Bearer  + token gerado**

**# ## ### **Cartão:****
**# ## ###  **
**# ## ### **origin****
**# ## ### http://localhost:8080/**
**# ## ### **Pagamento** **

**# ## ###     {**
**# ## ###          "boleto":null,**
**# ## ###         "cartao":{**
**# ## ###    	"nome":"Joao Almeida",**
**# ## ###     	"numero": "5142391129300290",**
**# ## ###     	"cvv": "123",**
**# ## ###     	"mes":"01",**
**# ## ###     	"ano":"2021",**
**# ## ###     	"qtd_parcelas":"10"**
**# ## ### 	},  **
**# ## ###     **
**# ## ### 	"valor":"1000.0",**
**# ## ### 	"quantidade":1,**
**# ## ### 	"tipoPagamento":"CARTAO",**
**# ## ### 	"usuario":{**
**# ## ###    	 "email":"joao@gmail.com"**
**# ## ### 	}**
**# ## ###       }**

**# ## ### Authorization**
**# ## ### Bearer  + token gerado**

**# ## ### O usuário poderá ver os detalhes de todas suas compras passando o email e o token gerado. Mostra todas as compras feitas por aquele usuário.**

**# ## ### **GET /api/compras/detalhes/{email}** Retorna todos os Pagamentos do Usuário passando o email**

**# ## ### se os dados passados incorretos retorna o erro **

**# ## ### Os dados do usuário poderá ser visto em  usuário Json passando o email e a autenticação.**

**# ## ### **GET /api/usuarios/findByEmail/{email}** Detalhes do usuário pelo email**

**# ## ### O usuário poderá verificar a sua compra feita pelo id, caso queira**

**# ## ### **GET /api/compras/detalhesCompra/{id}** Retorna os Pagamentos pelo id do usuário**


**# ## ###   **







