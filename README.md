# Sala do investidor – página de login

Esta pasta tem só a página de login. Nenhum número da empresa fica aqui.

- Login: Supabase Auth (projeto Neurobots Database). Usuário `x` vira `x@sala.neurobots.invalid`.
- Conteúdo: tabela `sala_conteudo` (id `sala`), entregue só a usuários ativos de `sala_usuarios` (RLS).
- Log: tabela `sala_eventos` (login, aba, cliques, tempo por aba, saída). Relatório: view `vw_sala_acessos` ou botão "Acessos" (login admin).
- Sessão: só na aba do navegador (sessionStorage); sai sozinha após 30 min sem uso.

Novo login ou troca de senha (SQL Editor do Supabase):

    select public.sala_criar_usuario('login', 'Nome', 'senha');

Desativar: `update sala_usuarios set ativo = false where login = 'login';`
