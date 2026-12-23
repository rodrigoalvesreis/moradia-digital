# Configuração do protótipo com Supabase

O site continua estático no GitHub Pages. O Supabase fornece autenticação, API e banco de dados. Nenhum dado inicial de participante está incluído no HTML ou no schema SQL.

## Preparar o Supabase

1. Crie um projeto Supabase.
2. No SQL Editor:
   - Se o projeto já usa o schema anterior deste protótipo, faça um backup e execute [`supabase/migrate_allocations.sql`](./supabase/migrate_allocations.sql). O script cria o catálogo e os vínculos, transfere os valores da antiga coluna `participants.groups` e só então remove essa coluna. A migração é transacional e aborta se encontrar nomes de alocação sem correspondência.
   - Para um projeto novo, execute [`supabase/schema.sql`](./supabase/schema.sql).
3. Crie contas de acesso para as pessoas autorizadas. Desative o cadastro público de usuários nas configurações de autenticação; a página oferece somente login.
4. Em Project Settings > API, copie a Project URL e a chave publicável (publishable/anon). Nunca use `service_role` no site.
5. Cole esses dois valores nas constantes `SUPABASE_URL` e `SUPABASE_ANON_KEY` no módulo JavaScript de [`prototipo.html`](./prototipo.html).

A chave publicável pode estar no frontend: as políticas de Row Level Security restringem leitura e escrita a usuários autenticados. Como todos os usuários autenticados podem gerenciar participantes e o catálogo de alocações, crie contas somente para pessoas confiáveis.

O catálogo inicial de alocações é inserido no banco pelo schema. Depois, use **Gerenciar alocações** no protótipo para criar, editar e ordenar squads/frentes. Uma alocação vinculada a participantes não pode ser excluída; remova os vínculos dos participantes primeiro.

## Atenção sobre versões anteriores

A versão anterior do HTML continha dados de participantes diretamente no arquivo. Removê-los da versão atual não os remove dos commits antigos do Git. Antes de publicar, verifique se o repositório ou o Pages já esteve público e se a exposição desses dados foi autorizada. Se for necessário removê-los do histórico, isso exige uma limpeza de histórico Git coordenada; este arquivo não altera commits anteriores.

## Publicar no GitHub Pages

Configure o GitHub Pages para publicar a branch principal a partir da raiz do repositório. O arquivo pode ser acessado em `/prototipo.html`.

## Migrar os dados existentes

Depois de configurar o Supabase e entrar no protótipo pelo mesmo navegador e endereço (origem) usado pela versão antiga, use **Migrar dados locais antigos** para enviar os dados v3/v4 que ainda estejam salvos no `localStorage`. O aplicativo pede confirmação e não apaga a cópia local. Se não houver dados locais disponíveis, use **Importar JSON** com um arquivo exportado pela versão anterior. A importação atualiza cadastros com a mesma matrícula e preserva os demais registros já existentes.

O aplicativo valida os dados no navegador e o banco aplica restrições de formato e acesso. O botão Exportar JSON permite manter uma cópia de segurança; depois da migração, alterações novas são salvas no Supabase, não no `localStorage`.
