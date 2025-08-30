# Computer Vision: Fundamentos

## Objetivos de Aprendizagem
- [ ] Pré-processar e **segmentar** imagens (visão geral).
- [ ] Entender **interpretação** e **técnicas generativas**.
- [ ] Conhecer **multimodal** (conceitos).

## Pré-requisitos
- Noções de DL.

## Conteúdo Essencial
- Pipelines: **leitura → resize → normalização**.  
- Tarefas: classificação, detecção, segmentação (conceitos).  
- **Multimodal** (texto+imagem) — visão geral.

## Exercício de Fixação (rápido)
- Escreva um pipeline que carrega imagens de uma pasta, aplica `resize` e salva tensores.

## Checklist de Verificação
- [ ] Sei normalizar imagens.  
- [ ] Sei diferenciar tarefas CV.  
- [ ] Sei descrever um pipeline mínimo.

## Recursos Recomendados
- Tutoriais Keras/PyTorch de visão.

---

# Desafio
**Enunciado:**  
Implemente um **segmentador simples** (dataset pequeno) usando modelo pré-treinado (ou **classificador** se preferir) e reporte métricas.

**Critérios de Avaliação (Rubrica):**
- [ ] Pipeline correto (0–3)
- [ ] Métricas e plots (0–3)
- [ ] Clareza/organização (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook + imagens resultantes + README.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Comece por **classificação** se recursos limitados.  
- Uso mínimo de **GPU**.  
- Pequeno **data augmentation**.  
- Atenção a **overfitting**.  
- Salve **inferencia** por lote.

**Extensões (Opcional):**
- Pequeno **demo** FastAPI com upload de imagem.
