# Agente n8n com Supabase — exercício individual

Agente conversacional para administrar produtos em uma tabela Supabase. O exercício adiciona estoque, identifica corretamente produtos homônimos antes de atualizar e exige uma confirmação em mensagem posterior antes de excluir.

## Estado da entrega

- Workflow criado, testado e publicado como versão **v1.2 — Saudação do assistente em português** no n8n Cloud pessoal.
- Projeto e tabela configurados no Supabase pessoal.
- Testes controlados concluídos; todos os registros fictícios foram removidos e a tabela terminou vazia.
- Repositório do GitHub **público**.
- Chat público habilitado, sem autenticação. Abriu sem login no navegador e respondeu à consulta de leitura; o teste em celular ainda precisa ser feito pelo aluno.
- Export JSON sanitizado incluído em [`workflow.json`](workflow.json). As referências de credenciais e metadados da instância foram removidos; ao importar, selecione credenciais próprias e publique explicitamente.

## Links

- Workflow n8n: <https://tiagopaiva93.app.n8n.cloud/workflow/R7mHdkAy3uYqFjor>
- Chat público do agente: <https://tiagopaiva93.app.n8n.cloud/webhook/bb51227f-e969-4aa7-b3c2-066eedcf26b0/chat>
- Projeto Supabase pessoal: <https://supabase.com/dashboard/project/ovzjdmlxngwkbvbnapha>
- Repositório GitHub: <https://github.com/TiagoPaivafoi/agente-n8n-supabase-alunos>
- Export do workflow: [`workflow.json`](workflow.json) (sanitizado e inativo para importação segura)

## Estrutura do workflow

1. **Gatilho de bate-papo** recebe as mensagens; chat hospedado, público e sem autenticação.
2. **Agente de IA** segue as regras de `system-message.md`.
3. **Google Gemini Chat Model** fornece o modelo de linguagem.
4. **Memória simples** mantém o contexto da conversa.
5. Ferramentas Supabase ligadas à tabela `produtos`:
   - `criar_produto` — cria produto com preço e estoque, com EAN opcional.
   - `obter_muitos_produtos` — consulta e apresenta candidatos com seus IDs.
   - `update_produto` — altera campos usando exclusivamente o ID confirmado.
   - `excluir_produto` — exclui somente um ID confirmado após nova mensagem de confirmação.

O workflow usa a credencial Supabase guardada no cofre do n8n. Segredos e valores de credenciais não pertencem ao repositório.

## Banco de dados

Projeto pessoal `agente-n8n-alunos`, tabela `public.produtos`:

| Coluna | Tipo | Regra |
| --- | --- | --- |
| `id` | `bigint` | chave primária identity |
| `produto` | `text` | obrigatório |
| `preco` | `double precision` | obrigatório, não negativo |
| `ean` | `text` | opcional |
| `estoque` | `int4` | obrigatório, padrão `0`, não negativo |

O SQL aplicado está em [`migration.sql`](migration.sql). RLS está habilitado; os privilégios CRUD da tabela e uso da sequência foram concedidos a `service_role` para a credencial usada pelo n8n.

## Segurança do agente

- **Atualização:** consultar antes de alterar; exibir ID, produto, preço e estoque; se houver homônimos, pedir que a pessoa selecione o ID. Mesmo com apenas um resultado, confirmar o ID. Atualizar exclusivamente pelo ID escolhido e somente os campos pedidos.
- **Exclusão:** nunca excluir na mesma mensagem do pedido. Primeiro localizar e mostrar ID e dados; depois pedir confirmação explícita daquele ID. Só excluir quando uma mensagem posterior confirmar o mesmo ID. Nunca excluir por nome nem em lote.
- **Estoque:** aceitar somente inteiro não negativo; mostrar o estoque nas consultas e reler o registro após gravações.
- **Acesso público:** qualquer pessoa com o link pode pedir operações CRUD na tabela. Use apenas como demonstração sem dados reais ou de clientes.
- **Credenciais:** nenhuma chave, token ou segredo deve ser colocado no workflow exportado ou neste repositório.

O texto integral do agente está em [`system-message.md`](system-message.md).

## Testes controlados realizados

Testes executados no chat de teste do workflow em 1 de dezembro de 2026, usando exclusivamente produtos fictícios:

1. **Criação e leitura:** criado `TESTE-AGENTE-N8N-20261201-01` (preço `1,23`, estoque `5`); o Supabase retornou ID `1` e a consulta confirmou ID, preço e estoque.
2. **Homônimos:** criados dois registros `TESTE-HOMONIMO-20261201`, IDs `2` e `3`, com preços e estoques diferentes.
3. **Atualização segura:** o agente exibiu os dois candidatos; após selecionar o ID `2`, atualizou somente o estoque para `9` e releu os dados do registro.
4. **Confirmação de exclusão:** para cada ID, o agente mostrou os dados e solicitou uma frase de confirmação em mensagem posterior. Os IDs `1`, `2` e `3` foram excluídos individualmente após a confirmação correspondente.
5. **Verificação final no Supabase:** uma nova consulta confirmou que a tabela não contém produtos.
6. **Chat público:** aberto sem login no navegador; uma consulta de leitura confirmou que a tabela de demonstração está vazia.

## Publicação e uso

O chat público usa o modo Hosted Chat e autenticação `None`. Qualquer pessoa que obtenha a URL poderá conversar com o agente e solicitar operações na tabela de demonstração. A confirmação de exclusão por ID reduz exclusões acidentais, mas não restringe quem pode usar o chat. Não use este fluxo com dados reais ou de clientes.

O arquivo `workflow.json` preserva os nós, parâmetros e conexões do workflow publicado, mas remove referências de credenciais, metadados da instância e IDs de workflow/versão; também fica com `active: false`. Ao importar no n8n, associe suas próprias credenciais antes de publicar.

Teste a URL acima no celular antes de entregar. O teste já realizado foi no navegador do computador; não foi possível validar em um aparelho celular.

## Plano de entrega

- [x] Criar projeto pessoal e tabela Supabase com `estoque int4`.
- [x] Configurar credencial Supabase no n8n e quatro ferramentas CRUD.
- [x] Configurar as regras de homônimos, confirmação de exclusão e estoque.
- [x] Testar criação, leitura, atualização por ID, exclusão confirmada e tabela vazia.
- [x] Publicar o chat público do workflow e verificar leitura sem login no navegador.
- [x] Criar o repositório público do GitHub.
- [x] Incluir export JSON sanitizado do workflow.
- [ ] Testar a URL pública em um celular.

