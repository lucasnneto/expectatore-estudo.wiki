# Geral
bAuth (Btree Auth) 🔐 é um sistema de autenticação centralizador da btree. De forma robusta e segura.

--- IMAGEM DO FLUXO AQUI ---

O Fluxo de login se da em 3 partes
1. Gera o nosso CSRF, onde é enviado o produto utilizado para gerar o token.
   > Que é um token secundário com função de utilizar as apis abertas do bAuth (como login e criação de conta)
2. Realização do login no bAuth em si utilizando redirecionamentos
   > Geração do Token bAuth e obtenção dos dados do usuário
3. Geração do token da aplicação nova
   > A partir do token bAuth, o mesmo pode ser utilizado para gerar um novo token da aplicação, além da obtenção dos dados do usuário.

# FrontEnd
## Pré Login

1. Geração do CSRF
   > Para gerar o CSRF utilize a API do bAuth para realizar essa geração pelo endpoint.

   > Obs.🟢: Cada CSRF só pode ser utilizado SOMENTE 1 VEZ

   > Obs.🟡: url_retorno é obrigatório a ser enviado (validar com BACKEND)
    ```
      GET /auth/login/csrf
      headers: {
        url_retorno: *APLICAÇÃO UTILIZADA*
      } 
    ```
2. Redirecionar para pagina de login do bAuth
   > Fazer redirect para pagina de login do bAuth [btreeauth.web.app/login](btreeauth.web.app/login)

   > Obs.🟡: csrf e url_retorno são obrigatórios a serem enviado como params (validar com BACKEND a URL_RETORNO)

   > Obs.🔴: para a url_retorno é necessario ser adicionada na lista de permissões do front e back
    ```
      Ex.:  btreeauth.web.app/login?csrf=123456789&url_retorno=TESTE
    ```

## Login
1. Durante o login no bAuth
   > Durante o login é feito uma validação do CSRF e url_retorno são validos e é realizado, após feito login é feito um redirecionamento de volta com base na url_retorno.

   > Obs.🟡: Caso enviado uma url_retorno inválida o redirect é desprezado.

## Pós Login
1. Redirecionamento para site criado
   > Após login no bAuth ele retorna para url enviado informações de token e idUser no params da URL (criptografado)

   > Obs.🔴: o bAuth sempre faz redirect para a url com final  "/pos-login".

    ```
      Ex.:  Ex.: teste.com.br/pos-login?data=DADOS_CRIPTOGRADOS
      Ex. dos dados criptografados: 
          {
            userId: "A1B2",
            token: "123456"
          }     
    ```
2. Realizar login no sistema criado
   > Realizar login no sistema interno enviando o userId e o token (bAuth) para realizar login

## Obtenção de dados de usuário
   > Para obter dados de usuário é necessário ter um token (bAuth) válido

   ```
      GET /auth/login
      Ex. body:
          {
             _id: '123456',
             nome: 'Teste',
             email: 'teste@teste.com',
             imagemUrl: teste.com/img,
             tema:'dark',
             idioma:'pt'
          } 
  ```