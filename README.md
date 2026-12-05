# td-exe3-1

Exercício do curso de Transformação Digital no Governo: API RESTful de tarefas, feita em Python com FastAPI.

Os dados ficam em memória e são apagados quando o processo reinicia.

## Estrutura

```
├── app/
│   ├── __init__.py
│   └── main.py          # a API
├── requirements.txt
├── README.md
└── .autograde-exercise
```

## Como rodar

Requer Python 3.10 ou superior.

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

A documentação interativa fica em `http://localhost:8000/docs`.

## Contrato da API

Base: `http://localhost:8000`

| Método | Rota            | Corpo de entrada                        | Resposta                              |
|--------|-----------------|-----------------------------------------|---------------------------------------|
| GET    | `/health`       | —                                       | 200 `{"status":"ok"}`                 |
| POST   | `/tarefas`      | `{"titulo": "<str>"}`                   | 201 a tarefa criada                   |
| GET    | `/tarefas`      | —                                       | 200 lista de tarefas                  |
| GET    | `/tarefas/{id}` | —                                       | 200 a tarefa; 404 se não existe       |
| PUT    | `/tarefas/{id}` | `{"titulo": "<str>", "concluida": bool}` | 200 a tarefa atualizada; 404 se não existe |

Corpo ausente ou inválido no POST e no PUT retorna 422.

Recurso tarefa:

```json
{ "id": 1, "titulo": "estudar APIs", "concluida": false }
```

## Exemplos (Prompt de Comando do Windows)

No `cmd`, o JSON precisa de aspas duplas por fora e `\"` por dentro. Aspas simples causam o erro `JSON decode error`.

```bat
curl -s -X POST http://localhost:8000/tarefas -H "Content-Type: application/json" -d "{\"titulo\":\"estudar APIs\"}"

curl -s http://localhost:8000/tarefas/1

curl -s -X PUT http://localhost:8000/tarefas/1 -H "Content-Type: application/json" -d "{\"titulo\":\"estudar REST\",\"concluida\":true}"

curl -s http://localhost:8000/tarefas
```

## Exemplos (PowerShell)

```powershell
Invoke-RestMethod http://localhost:8000/health

Invoke-RestMethod http://localhost:8000/tarefas -Method Post -ContentType "application/json; charset=utf-8" -Body '{"titulo":"estudar APIs"}'

Invoke-RestMethod http://localhost:8000/tarefas/1

Invoke-RestMethod http://localhost:8000/tarefas/1 -Method Put -ContentType "application/json; charset=utf-8" -Body '{"titulo":"estudar REST","concluida":true}'

Invoke-RestMethod http://localhost:8000/tarefas
```
-----

Criar um pull request informativo

 "Criando um sistema para gerar um CRUD com rest e enviar ao git"