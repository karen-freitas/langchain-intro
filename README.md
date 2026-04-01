# Langchain Intro

Aplicacao de exemplo com **Fastify** + **LangGraph** para processar uma mensagem via rota HTTP e aplicar uma transformacao com base na intencao detectada.

## O que este projeto faz

A API expoe o endpoint `POST /chat` e recebe um texto em `question`.

O fluxo do grafo:

1. Identifica a intencao da mensagem.
2. Se encontrar `upper`, converte para MAIUSCULAS.
3. Se encontrar `lower`, converte para minusculas.
4. Caso contrario, retorna uma mensagem de fallback.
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

Regras de validacao:

- `question` obrigatorio
- `question` deve ser string
- tamanho minimo: 5 caracteres

### Exemplos com cURL

Transformar para MAIUSCULAS:

```bash
curl -X POST http://localhost:3000/chat \
  -H "Content-Type: application/json" \
  -d '{"question":"make this message upper please"}'
```

Transformar para minusculas:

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

Os testes cobrem os 3 cenarios principais:

- rota com intencao `upper`
- rota com intencao `lower`
- rota com fallback para comando desconhecido
