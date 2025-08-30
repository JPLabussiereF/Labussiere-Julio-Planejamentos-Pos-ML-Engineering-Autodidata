# Aprendizado Não Supervisionado

## Objetivos de Aprendizagem
- [ ] Aplicar **clustering** (KMeans, DBSCAN).
- [ ] Usar **redução de dimensionalidade** (PCA/UMAP).
- [ ] Analisar **regras de associação** e **tópicos** (LDA).

## Pré-requisitos
- Conceitos de vetorização/normalização.

## Conteúdo Essencial
- **Clustering**: escolha de K, silhueta.  
- **Dimensionalidade**: PCA, UMAP (visualização).  
- **Associação/Tópicos**: princípios e aplicações.

## Exercício de Fixação (rápido)
- Rodar KMeans com 2–4 valores de K e comparar **silhueta**.

## Checklist de Verificação
- [ ] Sei escolher K.  
- [ ] Sei interpretar PCA.  
- [ ] Sei explicar quando usar LDA.

## Recursos Recomendados
- scikit-learn: unsupervised; artigos introdutórios.

---

# Desafio
**Enunciado:**  
Realize **segmentação** de clientes (clustering) e entregue **personas** + recomendações de ação.

**Critérios de Avaliação (Rubrica):**
- [ ] Segmentos coerentes (0–3)
- [ ] Métricas/visualizações (0–3)
- [ ] Relevância do insight (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook + imagens/plots + relatório curto.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Normalize dados.
- Teste 2–3 algoritmos.
- Valide com **silhueta**.
- Use **PCA/UMAP** para plot.
- Conecte com **ações**.

**Extensões (Opcional):**
- Validação fora da amostra.
