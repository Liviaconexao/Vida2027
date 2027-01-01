# VIDA — publicação institucional segura

## Destino proposto

- GitHub: novo repositório privado `vida-roda-da-vida`, na conta institucional com acesso autorizado.
- Vercel: projeto separado `vida-roda-da-vida`, ligado a esse repositório e à equipe institucional.
- Supabase: projeto separado e dedicado a VIDA, com Auth e Row-Level Security.

## Limite atual

O aplicativo v1 funciona **sem servidor** e salva os dados no navegador (`localStorage`). O arquivo `supabase/vida_schema.sql` é um **modelo de migração futura**, NÃO instalado, e o aplicativo ainda não possui login nem sincronização Supabase. Não é seguro alegar integração ativa.

## Segurança

- Não incluir backups pessoais `vida-resultados-anteriores-privado.json` no repositório GitHub ou no deployment.
- Não publicar chave `service_role` ou qualquer segredo Supabase no frontend.
- Usar políticas RLS para isolar dados de cada usuário, confirmar autenticação e obter consentimento informado antes de sincronizar dados de saúde.
- Evitar testes com dados reais em produção. Usar dados fictícios no QA.
- Revisar a Política de Privacidade e a LGPD antes de liberar o cadastro a terceiros.

## Passos de publicação

1. Na conta GitHub institucional, crie repositório **privado**, `vida-roda-da-vida`.
2. Publique os arquivos contidos nesta pasta na raiz do repositório (não a pasta aninhada).
3. Na Vercel institucional, importe o novo repositório; Framework `Other`, Root Directory `./`, Build Command e Output Directory em branco.
4. Teste formulário, salvamento local, roda, exportar/importar, instalação PWA em HTTPS e offline.
5. Somente com política de dados e autenticação aprovadas: provisionar projeto Supabase dedicado, aplicar e verificar políticas RLS e implementar sincronização client-side.
