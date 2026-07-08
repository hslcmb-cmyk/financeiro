# Finora - Controle Financeiro Pessoal

Aplicação web para controle financeiro pessoal, preparada para:

- Hospedagem na Vercel
- Login com Supabase Auth
- Banco de dados Supabase
- Dados separados por usuário

## Arquivos principais

- `outputs/index.html`: aplicação principal
- `package.json`: comandos usados pela Vercel
- `vite.config.js`: aponta a aplicação para a pasta `outputs`
- `vercel.json`: configuração da Vercel
- `supabase/schema.sql`: tabela e regras de segurança do banco
- `GUIA_PUBLICAR_ONLINE.md`: passo a passo completo
- `PASSO_A_PASSO_VISUAL.md`: passo a passo para subir clicando pelas telas

## Antes de publicar

No Supabase, rode o SQL do arquivo:

`supabase/schema.sql`

Na Vercel, configure estas variáveis:

```txt
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

Depois faça o deploy.
