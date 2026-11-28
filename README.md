# FocusBot API

API REST de chatbot com IA generativa, feita em Python com FastAPI. Ela recebe a mensagem do usuário, gera uma resposta com um modelo de linguagem da Mistral AI e salva cada conversa em um banco PostgreSQL hospedado no Supabase. O deploy é feito no Railway.

## Tecnologias

- **Python** e **FastAPI**: API e validação de dados com Pydantic
- **Mistral AI**: geração de respostas (modelo `mistral-medium`)
- **PostgreSQL (Supabase)**: histórico de conversas, acessado com `psycopg2`
- **Railway**: deploy na nuvem, com o servidor Uvicorn
- **python-dotenv**: configuração por variáveis de ambiente

## Como funciona

1. O cliente envia `user_id` e `message` para `POST /focusbot`.
2. A API envia a mensagem para a Mistral AI e recebe a resposta gerada.
3. A pergunta e a resposta são salvas na tabela `conversations`.
4. A API devolve a resposta ao cliente.

### Destaques da implementação

- **Pool de conexões** com o banco (`SimpleConnectionPool`, de 1 a 10 conexões), reaproveitadas a cada requisição.
- **Novas tentativas automáticas de conexão**: até 3 tentativas, com 5 segundos de intervalo e timeout de 10 segundos.
- **Validação das variáveis de ambiente** ao iniciar: a API não sobe se faltar alguma credencial.
- **Tratamento de erros** nas chamadas à Mistral AI e ao banco, sem derrubar a API.
- **Consultas parametrizadas** no SQL, o que evita SQL injection.

## Endpoint

### `POST /focusbot`

Requisição:

```json
{
  "user_id": "usuario-123",
  "message": "Me dê 3 dicas para manter o foco nos estudos."
}
```

Resposta:

```json
{
  "resposta": "..."
}
```

A documentação interativa (Swagger) fica em `/docs` quando a API está rodando.

## Como rodar localmente

### 1. Pré-requisitos

- Python 3.10 ou superior
- Uma chave de API da [Mistral AI](https://console.mistral.ai/)
- Um banco PostgreSQL (por exemplo, um projeto no [Supabase](https://supabase.com/))

### 2. Instale as dependências

```bash
git clone https://github.com/jonmb18/testando-fast-api.git
cd testando-fast-api
python -m venv venv
source venv/bin/activate   # no Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Crie a tabela no banco

Exemplo de tabela compatível com a API:

```sql
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    user_id TEXT NOT NULL,
    message TEXT NOT NULL,
    response TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto. Ele já está no `.gitignore` e **nunca deve ser enviado ao repositório**.

```env
MISTRAL_API_KEY=sua_chave_mistral
SUPABASE_URL=https://seu-projeto.supabase.co
SUPABASE_KEY=sua_chave_supabase
SUPABASE_HOST=host_do_banco
SUPABASE_PORT=5432
SUPABASE_DB=postgres
SUPABASE_USER=usuario_do_banco
SUPABASE_PASSWORD=senha_do_banco
```

### 5. Inicie a API

```bash
uvicorn main:app --reload
```

Acesse `http://localhost:8000/docs` para testar.

## Deploy no Railway

1. Conecte o repositório ao Railway.
2. Cadastre as mesmas variáveis do `.env` no painel **Variables** do serviço.
3. Defina o comando de start: `uvicorn main:app --host 0.0.0.0 --port $PORT`.

## Autor

**Jonathan Magalhães**: [LinkedIn](https://www.linkedin.com/in/jonathanbaiao) · [GitHub](https://github.com/jonathanmagalhaes)
