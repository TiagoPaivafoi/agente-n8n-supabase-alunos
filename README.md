# Agente n8n com Supabase — exercício individual

Agente conversacional para administrar produtos em uma tabela Supabase. O exercício adiciona estoque, identifica corretamente produtos homônimos antes de atualizar e exige uma confirmação em mensagem posterior antes de excluir.

## Estado da entrega

- Workflow criado e testado no n8n Cloud pessoal.
- Projeto e tabela configurados no Supabase pessoal.
- Testes controlados concluídos; todos os registros fictícios foram removidos e a tabela terminou vazia.
- Repositório do GitHub criado como **privado**.
- Aguardando exportação revisada do workflow JSON.
- Workflow ainda não publicado/ativado; link público do chat ainda não foi gerado. A ativação deve ocorrer somente depois de confirmar que o usuário aceita que qualquer pessoa com o link possa acionar as operações CRUD na tabela de demonstração.

## Links

- Workflow n8n: <https://tiagopaiva93.app.n8n.cloud/workflow/R7mHdkAy3uYqFjor>
- Projeto Supabase pessoal: <https://supabase.com/dashboard/project/ovzjdmlxngwkbvbnapha>
- Repositório GitHub (privado): <https://github.com/TiagoPaivafoi/agente-n8n-supabase-alunos>
- Chat público: pendente da publicação/ativação.

## Estrutura do workflow

1. **Gatilho de bate-papo** recebe as mensagens.
2. **Agente de IA** segue as regras de `system-message.md`.
3. **Google Gemini Chat Model** fornece o modelo de linguagem.
4. **Memória simples** mantém o contexto da conversa de teste.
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
- **Credenciais:** nenhuma chave, token ou segredo deve ser colocado no workflow exportado ou neste repositório.

O texto integral do agente está em [`system-message.md`](system-message.md).

## Testes controlados realizados

Testes executados no chat de teste do workflow em 1 de dezembro de 2026, usando exclusivamente produtos fictícios:

1. **Criação e leitura:** criado `TESTE-AGENTE-N8N-20261201-01` (preço `1,23`, estoque `5`); o Supabase retornou ID `1` e a consulta confirmou ID, preço e estoque.
2. **Homônimos:** criados dois registros `TESTE-HOMONIMO-20261201`, IDs `2` e `3`, com preços e estoques diferentes.
3. **Atualização segura:** o agente exibiu os dois candidatos; após selecionar o ID `2`, atualizou somente o estoque para `9` e releu os dados do registro.
4. **Confirmação de exclusão:** para cada ID, o agente mostrou os dados e solicitou uma frase de confirmação em mensagem posterior. Os IDs `1`, `2` e `3` foram excluídos individualmente após a confirmação correspondente.
5. **Verificação final:** uma nova consulta confirmou que a tabela não contém produtos.

## Publicação e uso

O workflow não está publicado nem ativo. Antes de criar um chat público, revise o workflow e confirme a exposição: qualquer pessoa que obtenha a URL poderá conversar com o agente e solicitar operações na tabela de demonstração. Não use este fluxo com dados reais ou de clientes.

Após aprovação e ativação, atualize este README com a URL pública e teste a abertura sem login em um celular. Verifique também que a publicação não revela credenciais e que a tabela segue sem dados reais.

## Plano de entrega

- [x] Criar projeto pessoal e tabela Supabase com `estoque int4`.
- [x] Configurar credencial Supabase no n8n e quatro ferramentas CRUD.
- [x] Configurar as regras de homônimos, confirmação de exclusão e estoque.
- [x] Testar criação, leitura, atualização por ID, exclusão confirmada e tabela vazia.
- [x] Criar repositório GitHub privado.
- [ ] Revisar e incluir export JSON sanitizado do workflow.
- [ ] Confirmar e ativar o workflow/chat público.
- [ ] Testar o link público em celular e registrar aqui o resultado.

