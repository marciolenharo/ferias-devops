# Férias DevOps

App web (PWA) para controlar férias e saldos do time DevOps. Os dados ficam no Supabase, no schema `ferias`.

- `index.html` é o app inteiro (HTML, CSS e JS).
- `manifest.webmanifest`, `sw.js` e `icons/` permitem instalar o app no iPhone e no Mac.
- O app chama as funções `public.ferias_dados`, `public.ferias_salvar` e `public.ferias_excluir`. Elas só respondem para usuários cadastrados em `ferias.acesso`.
- A chave no código é a chave publicável do Supabase. Ela pode ficar pública; quem protege os dados é o login junto com a tabela `ferias.acesso`.
