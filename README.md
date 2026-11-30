# Assistente pessoal multiagente (n8n)

Assistente de chat no n8n em que um agente orquestrador entende o pedido e delega a execução a três agentes especialistas: e-mail (Gmail), agenda (Google Calendar) e contatos (Google Contacts).

![Workflow do orquestrador](docs/workflow-geral.jpg)

## Contexto

Um único agente com todas as ferramentas de e-mail, agenda e contatos tende a misturar responsabilidades e errar a ordem das ações: enviar um e-mail antes de encontrar o endereço do contato, por exemplo. Este projeto separa a decisão da execução. O orquestrador decide o que fazer e reúne os dados necessários. Cada especialista só executa ações do seu domínio.

## Como funciona

1. A pessoa escreve no chat do n8n (**Chat Trigger**).
2. O **Agente Pessoal** (orquestrador) interpreta o pedido. Ele não escreve e-mails nem cria eventos: escolhe o especialista e passa a ele todas as informações necessárias.
3. Quando a ação envolve outra pessoa, o orquestrador busca o contato antes. Para enviar um e-mail ou criar um evento com participantes, o nome e o e-mail precisam vir do Agente de Contatos. Um rascunho não exige essa verificação.
4. O especialista executa a ação e devolve uma mensagem de sucesso ou de erro ao orquestrador, que responde à pessoa.

| Workflow | Ferramentas |
|---|---|
| `00 Projeto - MultiAgente` (orquestrador) | Chamadas aos três especialistas, Think (raciocínio antes de agir em pedidos ambíguos), Calculadora e memória da conversa |
| `01 AgenteEmail` | Enviar, responder, buscar e-mails, criar rascunho, buscar e adicionar etiquetas, marcar como não lido |
| `02 AgenteCalendario` | Buscar, criar (com ou sem participantes), atualizar e apagar eventos |
| `03 AgenteContato` | Buscar um contato, buscar todos, criar e atualizar |

Os prompts de sistema estão em `prompts/` e a descrição de cada agente, em `agents/`. Os especialistas seguem regras explícitas: não pedem informações à pessoa, não chamam outros agentes e não inventam IDs. O Agente de Contatos sempre busca antes de criar, para evitar duplicados.

| Agente de e-mail | Agente de agenda | Agente de contatos |
|---|---|---|
| ![Workflow de e-mail](docs/workflow-agente-email.jpg) | ![Workflow de agenda](docs/workflow-agente-calendario.jpg) | ![Workflow de contatos](docs/workflow-agente-contatos.jpg) |

## Tecnologias

n8n (AI Agent, Execute Workflow, Gmail, Google Calendar, Google Contacts), LLM `openai/gpt-5.1` via OpenRouter.

## Como executar

1. Em uma instância do n8n, importe primeiro os especialistas: `workflows/agente-email.json`, `workflows/agente-calendario.json` e `workflows/agente-contatos.json`.
2. Importe o orquestrador, `workflows/agente-pessoal.json`. Nos nós **AgenteEmail**, **AgenteCalendario** e **AgenteContato**, selecione de novo o workflow correspondente, porque os IDs mudam na importação.
3. Crie as credenciais do Gmail, do Google Calendar e do Google Contacts (OAuth2) e da OpenRouter, e associe cada uma aos nós.
4. Nos nós do Google Calendar, escolha a sua agenda.
5. Abra o chat do orquestrador e faça um pedido, por exemplo: "marque uma reunião com a Ana amanhã às 10h".

## Estrutura do repositório

```
workflows/   os quatro workflows do n8n em JSON
prompts/     prompt de sistema de cada agente
agents/      responsabilidades de cada agente
docs/        imagens dos workflows
```

## Limitações

- O agente de e-mail pode enviar mensagens. Para uso real, vale restringir o envio e manter só rascunhos.
- Como cada especialista é um workflow separado, um pedido pode gerar várias chamadas ao modelo.
