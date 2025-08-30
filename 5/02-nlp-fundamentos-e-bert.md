# NLP: Fundamentos e BERT

## Objetivos de Aprendizagem
- [ ] Pré-processar textos (tokenização, limpeza).
- [ ] Entender **bag-of-words**, **embeddings**, **word2vec**.
- [ ] Aplicar **BERT** (visão geral) para classificação.

## Pré-requisitos
- Python básico; noções de vetores.

## Conteúdo Essencial
- **Representações**: BoW, TF-IDF, embeddings.  
- **Modelos**: *fine-tuning* de BERT (conceitos).  
- **Avaliação**: F1, matriz de confusão, estratificação.

## Exercício de Fixação (rápido)
- Treine um classificador com **TF-IDF + LogReg** em dataset de texto pequeno.

## Checklist de Verificação
- [ ] Sei preparar texto.  
- [ ] Sei comparar BoW vs embeddings.  
- [ ] Sei quando usar BERT.

## Recursos Recomendados
- HuggingFace (tutoriais), scikit-learn (texto).

---

# Desafio
**Enunciado:**  
Monte um **classificador de sentimento** com TF-IDF vs *fine-tuning* leve (ou *feature extraction*) de BERT e compare.

**Critérios de Avaliação (Rubrica):**
- [ ] Preparação de dados correta (0–3)
- [ ] Comparação justa e métricas (0–3)
- [ ] Clareza e replicação (0–2)
- [ ] Documentação de trade-offs (0–2)

**Entregáveis:**
- Notebook + relatório com resultados.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Balanceamento e **estratificação**.
- Limite de **épocas** pequeno.
- Controle **seed**.
- Logue **tempo de treino**.
- Explique **custos**.

**Extensões (Opcional):**
- Tuning de *learning rate* e *freeze* parcial.
