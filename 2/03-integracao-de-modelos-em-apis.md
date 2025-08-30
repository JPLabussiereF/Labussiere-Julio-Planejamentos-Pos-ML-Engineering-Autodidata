# Integração de Modelos em APIs

## Objetivos de Aprendizagem
- [ ] Serializar modelos (`joblib/pickle`) e carregar com segurança.
- [ ] Versionar artefatos e controlar dependências.
- [ ] Implementar **/health**, **/predict** e **/version**.

## Pré-requisitos
- [Métricas e Avaliação](../1/03-metricas-e-avaliacao.md), [FastAPI](./02-fastapi-e-pydantic.md).

## Conteúdo Essencial
- **Treino** → **artefato** (`model.pkl`) → **serving**.  
- **Estratégias de versionamento** e compatibilidade de schema.  
- **Erros comuns** (dtype, escalas, ordem de features).

### Exemplo
```python
import joblib
from sklearn.pipeline import Pipeline
pipe: Pipeline = joblib.load("models/model.pkl")
# receber payload -> transformar -> pipe.predict(...)
```

## Exercício de Fixação (rápido)
- Implemente `/version` retornando hash/semver do modelo carregado.

## Checklist de Verificação
- [ ] Modelo carregado uma única vez (startup).  
- [ ] Compatibilidade de schema garantida.  
- [ ] Logs com versão do artefato.

## Recursos Recomendados
- scikit-learn (persistência), guias de versionamento semântico.

---

# Desafio
**Enunciado:**  
Crie `train.py` que treina e **salva** o modelo com metadados (timestamp/versão) e `serve.py` (FastAPI) que **carrega** e expõe `/predict` e `/version`.

**Critérios de Avaliação (Rubrica):**
- [ ] Pipeline reproduzível (0–3)
- [ ] Artefato versionado (0–3)
- [ ] API funcional e validada (0–2)
- [ ] Logs claros e úteis (0–2)

**Entregáveis:**
- `train.py`, `models/`, `serve.py`, README com como rodar.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Use `Pipeline`.  
- Salve **pré-processamento** junto do modelo.  
- Documente **features esperadas**.  
- Registre **random_state**.  
- Escreva **testes** básicos.

**Extensões (Opcional):**
- Endpoint `/health` com checagens de artefatos.
