# Guia para publicar o Finora online

Este guia deixa o sistema acessível de qualquer lugar usando:

- Vercel: hospeda o site.
- Supabase: guarda login e dados na nuvem.

O Google Drive sozinho não resolve a sincronização dos dados. Ele pode guardar o arquivo, mas cada navegador continuaria com dados separados. O Supabase resolve isso.

## 1. Criar a conta no Supabase

1. Acesse https://supabase.com
2. Clique em `Start your project`.
3. Entre com uma conta Google ou crie uma conta.
4. Clique em `New project`.
5. Escolha uma organização.
6. Preencha:
   - `Name`: Finora
   - `Database Password`: crie uma senha forte e guarde.
   - `Region`: escolha a mais próxima.
7. Clique em `Create new project`.

Espere alguns minutos até o projeto ficar pronto.

## 2. Criar o banco de dados

1. Dentro do projeto Supabase, vá em `SQL Editor`.
2. Clique em `New query`.
3. Abra este arquivo do projeto:
   - `supabase/schema.sql`
4. Copie todo o conteúdo dele.
5. Cole no SQL Editor do Supabase.
6. Clique em `Run`.

Isso cria a tabela `user_finance_data` e as regras de segurança para que cada usuário veja apenas seus próprios dados.

## 3. Ativar login por email e senha

1. No Supabase, vá em `Authentication`.
2. Clique em `Providers`.
3. Procure `Email`.
4. Deixe `Email` ativado.
5. Para facilitar no início, desative confirmação obrigatória de email se aparecer uma opção como `Confirm email`.

Depois você pode ligar confirmação de email novamente, se quiser mais segurança.

## 3.1. Configurar recuperação de senha

Para o botão `Recuperar acesso` enviar email, confira isto no Supabase:

1. No Supabase, vá em `Authentication`.
2. Clique em `URL Configuration`.
3. Em `Site URL`, coloque o endereço principal do seu site na Vercel.
   Exemplo:
   `https://finora.vercel.app`
4. Em `Redirect URLs`, adicione também o mesmo endereço.
5. Salve.

Se o email não chegar:

1. Confira a caixa de spam/lixo eletrônico.
2. Confirme se o email digitado é exatamente o email da conta criada.
3. No Supabase, veja se `Authentication > Providers > Email` está ativado.
4. Se estiver usando o plano gratuito do Supabase, pode existir limite de envio de emails.
5. Depois de alterar a `Site URL` ou `Redirect URLs`, faça um novo teste pelo site publicado.

## 4. Pegar as chaves do Supabase

1. No Supabase, vá em `Project Settings`.
2. Clique em `API`.
3. Copie:
   - `Project URL`
   - `anon public`

Você vai colar esses dois valores na Vercel.

## 5. Criar conta na Vercel

1. Acesse https://vercel.com
2. Clique em `Sign Up`.
3. Entre com sua conta GitHub, Google ou email.

## 6. Enviar o projeto para a Vercel

A forma mais simples para quem não programa:

1. Crie uma conta no GitHub em https://github.com
2. Crie um novo repositório, por exemplo `finora`.
3. Envie estes arquivos do projeto para o repositório:
   - `outputs/index.html`
   - `package.json`
   - `vite.config.js`
   - `vercel.json`
   - `.env.example`
   - `supabase/schema.sql`
   - `GUIA_PUBLICAR_ONLINE.md`

Depois:

1. Entre na Vercel.
2. Clique em `Add New`.
3. Clique em `Project`.
4. Escolha o repositório `finora`.
5. Clique em `Import`.

## 7. Configurar as variáveis na Vercel

Na tela de configuração do projeto na Vercel:

1. Procure `Environment Variables`.
2. Adicione:

Nome:
`VITE_SUPABASE_URL`

Valor:
cole o `Project URL` do Supabase.

3. Adicione outra:

Nome:
`VITE_SUPABASE_ANON_KEY`

Valor:
cole a chave `anon public` do Supabase.

4. Clique em `Deploy`.

## 8. Usar o sistema

1. Ao final do deploy, a Vercel vai mostrar um link parecido com:
   `https://finora.vercel.app`
2. Abra esse link.
3. Para o primeiro acesso de uma pessoa, digite nome, email e senha e clique em `Criar conta`.
4. Depois disso, use o mesmo email e senha e clique em `Entrar`.
5. Se você clicar em `Entrar` com email/senha que não existem, o sistema deve bloquear.

Agora você pode abrir no trabalho, em casa ou no celular e ver os mesmos dados.

## 9. Como saber se está sincronizando

Depois de entrar no sistema, no rodapé da barra lateral deve aparecer:

`Sincronizado na nuvem`

Se aparecer:

`Modo local`

em um site publicado, então as chaves do Supabase não foram configuradas na Vercel ou você está vendo uma versão antiga do deploy. O site publicado não deve ser usado em modo local.

## 10. Erro: Supabase não está configurado

Se aparecer a mensagem:

`Supabase não está configurado`

faça esta conferência:

1. Abra a Vercel.
2. Entre no projeto do Finora.
3. Vá em `Settings`.
4. Clique em `Environment Variables`.
5. Veja se existem exatamente estes dois nomes:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
6. Confira se não há espaços antes/depois dos valores.
7. Salve.
8. Vá em `Deployments`.
9. Clique nos três pontinhos do último deploy.
10. Clique em `Redeploy`.

Importante: depois de criar ou alterar variáveis na Vercel, precisa fazer novo deploy. A Vercel não aplica variáveis novas em um deploy antigo.

Também confira se você subiu o projeto completo, não apenas o arquivo `outputs/index.html`. A Vercel precisa destes arquivos para fazer o build:

- `package.json`
- `vite.config.js`
- `vercel.json`
- `outputs/index.html`

## 11. Segurança de usuários

Cada usuário fica separado pelo `auth.uid()` do Supabase.

Isso significa:

- Uma pessoa não deve conseguir entrar digitando qualquer coisa.
- `Entrar` só funciona com conta existente.
- `Criar conta` cria uma conta nova.
- A tabela `user_finance_data` usa regras de segurança para cada usuário ver apenas seus próprios dados.

## 12. Arquivos importantes

- `outputs/index.html`: aplicação principal.
- `supabase/schema.sql`: estrutura do banco.
- `package.json`: comandos para a Vercel construir o site.
- `vite.config.js`: diz que o site está dentro da pasta `outputs`.
- `vercel.json`: configuração da hospedagem.
- `.env.example`: exemplo das chaves que você precisa cadastrar.

## Referências oficiais

- Supabase JavaScript: https://supabase.com/docs/reference/javascript/installing
- Supabase Auth com senha: https://supabase.com/docs/guides/auth/passwords
- Supabase Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- Vercel Deployments: https://vercel.com/docs/deployments
- Vercel Environment Variables: https://vercel.com/docs/environment-variables
