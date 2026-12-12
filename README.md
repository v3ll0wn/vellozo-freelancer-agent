# Vellozo Freelancer Agent

Painel pessoal para organizar oportunidades freelance, clientes e propostas.

## Estado atual
- Aplicação estática em HTML/CSS/JavaScript.
- Cadastro, edição e exclusão de oportunidades e clientes.
- Filtros por status e busca.
- Gerador de propostas baseado exclusivamente nos dados preenchidos.
- Exportação de backup JSON.
- Persistência local via localStorage.
- Nenhum envio externo automático: o usuário revisa e aprova contatos e propostas.

## Desenvolvimento
Abra `index.html` em um navegador ou publique na Vercel como projeto estático.

## Próximas integrações
1. Conectar Supabase Auth e persistência multi-dispositivo.
2. Configurar variáveis de ambiente apenas no backend/hosting.
3. Implementar análise de oportunidades com IA via função server-side.
4. Adicionar fontes de oportunidades respeitando login, termos e limites de cada plataforma.

Nunca coloque chaves secretas no código do navegador ou no repositório.
