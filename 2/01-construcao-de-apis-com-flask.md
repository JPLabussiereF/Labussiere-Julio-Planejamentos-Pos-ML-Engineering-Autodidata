# Construção de APIs com Flask

## Objetivos de Aprendizagem
- [ ] Compreender por que engenheiros de ML precisam de **APIs**.
- [ ] Criar endpoints básicos (`/health`, `/predict`).
- [ ] Serializar e desserializar JSON.

## Pré-requisitos
- [Fundamentos de IA/ML](../1/01-fundamentos-ia-ml.md), [Python p/ ML](../1/02-python-para-ml.md).

## Conteúdo Essencial
- **Flask**: app mínimo, rotas, métodos HTTP, status codes.  
- **Entrada/Saída**: schemas simples, erros comuns.

### Exemplo
```python
from flask import Flask, request, jsonify
app = Flask(__name__)

@app.get("/health")
def health(): return {"status": "ok"}

@app.post("/predict")
def predict():
    payload = request.get_json()
    # x = preparar(payload)
    # yhat = modelo.predict([x])[0]
    return jsonify({"prediction": 1})

if __name__ == "__main__":
    app.run()
```

## Exercício de Fixação (rápido)
- Adicione tratamento de erros (400/422) e um **schema** simples de entrada.

## Checklist de Verificação
- [ ] `/health` funciona.  
- [ ] `/predict` recebe JSON válido.  
- [ ] Códigos e mensagens de erro adequados.

## Recursos Recomendados
- Documentação Flask, tutoriais introdutórios.

---

# Desafio
**Enunciado:**  
Implemente uma **API Flask** que carrega um modelo treinado (`model.pkl`) e responde previsões com validação básica.

**Critérios de Avaliação (Rubrica):**
- [ ] Correção das rotas (0–3)
- [ ] Validação e erros (0–3)
- [ ] Organização do projeto (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Código da API + instruções `curl`/`requests` no README.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Modele o **payload**.
- Logue requisições.
- Separe **config**.
- Versione o **modelo**.
- Escreva **tests** simples.

**Extensões (Opcional):**
- Benchmark de **latência** local.
