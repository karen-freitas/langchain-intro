# Langchain Intro

Aplicação de exemplo com **Fastify** + **LangGraph** para processar uma mensagem via rota HTTP e aplicar uma transformação com base na intenção detectada.

## O que este projeto faz

A API expõe o endpoint `POST /chat` e recebe um texto em `question`.

O fluxo do grafo:

1. Identifica a intenção da mensagem.
2. Se encontrar `upper`, converte para MAIÚSCULAS.
3. Se encontrar `lower`, converte para minúsculas.
4. Caso contrário, retorna uma mensagem de fallback.
5. Retorna o resultado final como resposta da API.

## Tecnologias

- Node.js 20
- TypeScript (executado com suporte nativo do Node)
- Fastify
- LangChain
- LangGraph

## Como executar

### Rodar API em desenvolvimento

```bash
npm run dev
```

Servidor em:

- `http://localhost:3000`

### Rodar LangGraph CLI (dev)

```bash
npm run langgraph:serve
```

## Endpoint

### `POST /chat`

Request JSON:

```json
{
  "question": "make this uppercase"
}
```

Regras de validação:

- `question` obrigatório
- `question` deve ser string
- tamanho mínimo: 5 caracteres

### Exemplos com cURL

Transformar para MAIÚSCULAS:

```bash
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"make this message upper please"}'
```

Transformar para minúsculas:

```bash
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"MAKE THIS MESSAGE LOWER PLEASE"}'
```

Comando desconhecido (fallback):

```bash
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"hello there"}'
```

Resposta esperada:

```text
Unknown command. Try 'make this uppercase' or 'convert to lowercase'
```

## Testes

Executar testes:

```bash
npm run test
```

Modo watch para testes:

```bash
npm run test:dev
```

Os testes cobrem os 3 cenários principais:

- rota com intenção `upper`
- rota com intenção `lower`
- rota com fallback para comando desconhecido
