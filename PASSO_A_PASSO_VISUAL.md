# Passo a passo visual para publicar

Este caminho é para fazer tudo pelas telas, sem usar terminal.

## Parte 1 - Preparar o Supabase

1. Acesse https://supabase.com
2. Entre na sua conta.
3. Clique em `New project`.
4. Crie o projeto.
5. Depois que abrir, vá em `SQL Editor`.
6. Clique em `New query`.
7. Abra no seu computador o arquivo:
   `supabase/schema.sql`
8. Copie tudo.
9. Cole no Supabase.
10. Clique em `Run`.

## Parte 2 - Pegar as chaves do Supabase

1. No Supabase, clique em `Project Settings`.
2. Clique em `API`.
3. Copie o `Project URL`.
4. Copie a chave `anon public`.

Você vai usar estes dois valores na Vercel.

## Parte 3 - Subir os arquivos pelo GitHub

1. Acesse https://github.com
2. Clique em `New repository`.
3. Nome sugerido: `finora`
4. Clique em `Create repository`.
5. Clique em `uploading an existing file`.
6. Arraste estes arquivos e pastas para a tela:

```txt
outputs/
supabase/
package.json
vite.config.js
vercel.json
.env.example
README.md
GUIA_PUBLICAR_ONLINE.md
PASSO_A_PASSO_VISUAL.md
```

7. Clique em `Commit changes`.

## Parte 4 - Publicar na Vercel

1. Acesse https://vercel.com
2. Clique em `Add New`.
3. Clique em `Project`.
4. Escolha o repositório `finora`.
5. Clique em `Import`.

Na tela de configuração:

1. Procure `Environment Variables`.
2. Adicione:

```txt
Name: VITE_SUPABASE_URL
Value: cole o Project URL do Supabase
```

3. Adicione:

```txt
Name: VITE_SUPABASE_ANON_KEY
Value: cole a chave anon public do Supabase
```

4. Clique em `Deploy`.

## Parte 5 - Atualizar depois

Sempre que eu fizer uma alteração aqui:

1. Entre no GitHub.
2. Abra o repositório `finora`.
3. Substitua os arquivos alterados.
4. Clique em `Commit changes`.
5. A Vercel publica sozinha.

Se alterar variáveis na Vercel:

1. Vá em `Deployments`.
2. Clique nos três pontinhos do último deploy.
3. Clique em `Redeploy`.

## Teste correto

Depois do deploy:

1. Abra o site em aba anônima.
2. Tente clicar em `Entrar` com dados aleatórios.
3. O sistema deve bloquear.
4. Clique em `Criar conta` com email e senha reais.
5. Entre com essa conta.
6. O dashboard deve começar vazio para usuário novo.
