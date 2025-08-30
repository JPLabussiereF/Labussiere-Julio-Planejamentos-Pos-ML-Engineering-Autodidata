# ML Avançado (otimização, avaliação robusta, diagnóstico)

## Objetivos de Aprendizagem
- [ ] Aplicar **técnicas de otimização** (search avançado).
- [ ] Construir **avaliação robusta** (leakage, *time-based split*).
- [ ] Diagnosticar **over/underfitting** e *drift*.

## Pré-requisitos
- Tópicos de S1–S3 do mês.

## Conteúdo Essencial
- **Random/Bayes Search**, *early stopping*.  
- **Validação robusta**: *nested CV*, *walk-forward*.  
- **Diagnóstico**: curvas, *learning curves*, SHAP (*opcional*).

## Exercício de Fixação (rápido)
- Rodar **RandomizedSearchCV** e comparar com *grid search*.

## Checklist de Verificação
- [ ] Sei escolher esquema de validação.  
- [ ] Sei interpretar over/underfitting.  
- [ ] Sei aplicar *early stopping* (quando aplicável).

## Recursos Recomendados
- scikit-learn, artigos de validação.

---

# Desafio
**Enunciado:**  
Monte um **experimento** com validação robusta (ex.: *walk-forward* em séries) e relatório de comparação com abordagem ingênua.

**Critérios de Avaliação (Rubrica):**
- [ ] Esquema de validação correto (0–3)
- [ ] Métricas coerentes (0–3)
- [ ] Diagnóstico/plots (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook + dados amostra + README.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Comece simples.
- Documente **suposições**.
- Use semente fixa.
- Salve **artefatos**.
- Explique **limitações**.

**Extensões (Opcional):
- Tracking com MLflow (básico).
