# Integração 99Freelas — plano técnico

## Regra de elegibilidade (obrigatória)
- Importar e exibir somente projetos sem o badge/ícone de coroa ("Projeto exclusivo").
- Se o badge não puder ser verificado, marcar como "não verificado" e não recomendar para candidatura.
- Nunca contornar projetos exclusivos, assinatura, CAPTCHA, autenticação ou limites da plataforma.
- Não acessar nem recomendar ofertas de conteúdo adulto; o titular da conta é menor de 18 anos.
- Não enviar propostas, mensagens, aceitar contratos ou assumir compromissos automaticamente.

## Estado verificado em 2026-12-12
- Busca manual assistida no 99Freelas retornou 48 resultados relacionados a desenvolvimento web nas primeiras páginas.
- Foram identificados 46 sem coroa e 2 exclusivos com coroa (descartados).
- A plataforma não apresentou filtro específico para excluir projetos exclusivos.
- Não foi confirmada API pública oficial.
- Acesso via sessão do navegador funciona para leitura assistida, mas a automação não deve ser confundida com uma integração persistente do site publicado.

## Arquitetura proposta
1. Adaptador de leitura autorizado: navegação assistida em páginas acessíveis pela conta do usuário; extrair apenas dados visíveis e permitidos.
2. Normalização: `external_id`, `source`, `source_url`, `title`, `description`, `budget_cents`, `deadline`, `category`, `proposal_count`, `premium_badge`, `badge_checked_at`, `first_seen_at`, `last_seen_at`.
3. Filtro fail-closed: `premium_badge = true` descarta; `premium_badge = null` não entra na lista recomendada.
4. Deduplicação por `source + external_id`; atualização dos campos e `last_seen_at`.
5. Persistência no Supabase com RLS e associação ao usuário autenticado.
6. Painel: estados "Nova", "Analisada", "Favorita", "Proposta preparada", "Enviada manualmente", "Em negociação", "Fechada" e "Descartada".
7. IA: análise de aderência, risco/complexidade, preço estimado e proposta baseada somente nas habilidades reais do usuário.
8. Aprovação humana obrigatória antes de qualquer envio externo.

## Segurança e limites
- Nunca armazenar senha, cookies ou tokens de sessão do 99Freelas no frontend, no GitHub ou em logs.
- Não tentar extrair APIs privadas, contornar controles ou reproduzir endpoints internos sem autorização/documentação.
- Não afirmar sincronização em tempo real ou 24/7 sem backend agendado e um método de integração permitido.
- A sessão TinyFish é uma sessão de navegador separada; sua existência não significa que o site hospedado possa acessar essa sessão.
- Antes de implementar gravação no banco, mapear o usuário autenticado e validar o schema/RLS existente. Não inserir dados com user_id presumido.

## Próximas etapas
- Confirmar método de integração permitido e estável (API/documentação oficial ou fluxo de exportação autorizado).
- Implementar tabela de origem externa e índice único, preferencialmente por migration versionada no repositório.
- Implementar Edge Function/worker de ingestão com autenticação server-side e validação de badge.
- Conectar frontend ao Supabase usando apenas chave publicável e sessão autenticada.
- Testar com fixtures sem coroa, com coroa e badge ausente antes de publicar.
