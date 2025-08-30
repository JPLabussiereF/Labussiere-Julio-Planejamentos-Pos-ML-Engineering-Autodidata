# FastAPI e Pydantic

## Objetivos de Aprendizagem
- [ ] Definir modelos de dados com **Pydantic**.
- [ ] Usar **docs automáticas** (`/docs`, `/redoc`).
- [ ] Medir latência p95 e escrever testes de API.

## Pré-requisitos
- [Construção de APIs com Flask](./01-construcao-de-apis-com-flask.md).

## Conteúdo Essencial
- **FastAPI**: rotas, *dependency injection*, background tasks.  
- **Pydantic**: validação e tipagem.  
- **Testes** com `httpx`/`pytest`.

### Exemplo
```python
from fastapi import FastAPI
from pydantic import BaseModel

class Input(BaseModel):
    a: float
    b: float

app = FastAPI()

@app.post("/predict")
def predict(x: Input):
    return {"sum": x.a + x.b}
```

## Exercício de Fixação (rápido)
- Crie um modelo Pydantic com validação (ranges, tipos) e um teste unitário.

## Checklist de Verificação
- [ ] `/docs` e `/redoc` disponíveis.  
- [ ] Testes passando (≥70%).  
- [ ] p95 medido e documentado.

## Recursos Recomendados
- Docs FastAPI e Pydantic.

---

# Desafio
**Enunciado:**  
Reescreva a API do desafio anterior em **FastAPI**, usando **Pydantic** para entrada/saída e adicionando testes automatizados.

**Critérios de Avaliação (Rubrica):**
- [ ] Modelos de dados bem definidos (0–3)
- [ ] Testes (≥80%) (0–3)
- [ ] Benchmark p95 documentado (0–2)
- [ ] Estrutura clara e tipagem (0–2)

**Entregáveis:**
- Código, `tests/`, relatório de benchmark no README.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Separe **schemas** em módulo próprio.
- Use **settings**/env.
- Gere **OpenAPI**.
- Faça **fixtures** de teste.
- Documente **exemplos** de requisição.

**Extensões (Opcional):**
- Rota `/metrics` com contadores simples.
