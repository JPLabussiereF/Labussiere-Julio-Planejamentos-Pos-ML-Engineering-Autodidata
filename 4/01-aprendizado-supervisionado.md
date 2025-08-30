# Aprendizado Supervisionado

## Objetivos de Aprendizagem
- [ ] Preparar dados, treinar e avaliar **classificação** e **regressão**.
- [ ] Aplicar **regularização** e **ajuste fino**.
- [ ] Usar **pipelines** e **grid/random search**.

## Pré-requisitos
- Fundamentos do Mês 1 e 2.

## Conteúdo Essencial
- **Modelos**: Regressão Logística/Linear, Árvores, Ensembles (RF/GBM).  
- **Técnicas**: transformação, seleção de features, regularização (L1/L2).

## Exercício de Fixação (rápido)
- Comparar LogReg vs RandomForest em 2 métricas e discutir *bias/variance*.

## Checklist de Verificação
- [ ] Sei construir `Pipeline`.  
- [ ] Sei fazer *grid search* com CV.  
- [ ] Sei identificar over/underfitting.

## Recursos Recomendados
- scikit-learn: tutoriais de supervised learning.

---

# Desafio
**Enunciado:**  
Treine um **classificador** com pipeline completo (prep + modelo) e entregue relatório com métricas e *feature importance*.

**Critérios de Avaliação (Rubrica):**
- [ ] Pipeline correto (0–3)
- [ ] Métricas adequadas (0–3)
- [ ] Interpretação e clareza (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook `supervisionado.ipynb` + artefatos salvos.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Fixe **semente**.  
- Considere **estratificação**.  
- Use **SHAP** opcionalmente.  
- Compare **duas métricas**.  
- Documente decisões.

**Extensões (Opcional):**
- Validação temporal (series).
