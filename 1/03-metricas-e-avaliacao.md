# Métricas e Avaliação

## Objetivos de Aprendizagem
- [ ] Escolher métricas coerentes com o problema.
- [ ] Usar `train/test split` e **validação cruzada**.
- [ ] Interpretar **AUC**, **F1**, **MAE/RMSE**.

## Pré-requisitos
- `pandas`, `scikit-learn`.

## Conteúdo Essencial
- **Classificação**: Acurácia, Precisão, Revocação, F1, ROC-AUC.  
- **Regressão**: MAE, MSE, RMSE, R².  
- **CV**: `KFold`, `StratifiedKFold`, `cross_val_score`.  
- **Pipelines** e *grid search*.

### Exemplo
```python
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X, y, cv=5, scoring="roc_auc")
print(scores.mean())
```

## Exercício de Fixação (rápido)
- Compare **3 modelos** (ex.: LogReg, Tree, RandomForest) em um dataset de classificação e reporte **AUC e F1**.

## Checklist de Verificação
- [ ] Sei quando usar AUC vs F1.  
- [ ] Uso CV estratificado quando necessário.  
- [ ] Registro resultados de forma reproduzível.

## Recursos Recomendados
- scikit-learn — *Model evaluation*.

---

# Desafio
**Enunciado:**  
Crie um **relatório de avaliação** (notebook) comparando 3 modelos e 3 métricas. Inclua seção de **risco de overfitting** e **curva de aprendizado**.

**Critérios de Avaliação (Rubrica):**
- [ ] Correção das métricas (0–3)
- [ ] Validação adequada (0–3)
- [ ] Clareza do relatório (0–2)
- [ ] Reprodutibilidade do notebook (0–2)

**Entregáveis:**
- Notebook `avaliacao.ipynb` + CSV de resultados.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Fixe **random_state**.
- Use `Pipeline`.
- Mostre matriz de confusão.
- Salve gráficos.
- Explique decisões.

**Extensões (Opcional):**
- Inclusão de **calibração** de probabilidades.
