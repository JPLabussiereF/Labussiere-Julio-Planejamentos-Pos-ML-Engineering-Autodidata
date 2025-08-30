# Sistemas de Recomendação

## Objetivos de Aprendizagem
- [ ] Aplicar **filtragem colaborativa** e **popularidade**.
- [ ] Entender **fatoração de matriz** (MF).
- [ ] Considerar **produção** (cold-start, latência).

## Pré-requisitos
- Métricas de ranking (prec@k, MAP) — revisão rápida.

## Conteúdo Essencial
- **Heurísticas** (popularidade, item-item).  
- **MF** e incorporação de viés.  
- **Servir em produção** (caches, atualizações).

## Exercício de Fixação (rápido)
- Implementar **recomendação por popularidade** com janela móvel.

## Checklist de Verificação
- [ ] Sei medir ranking.  
- [ ] Sei implementar baseline.  
- [ ] Sei discutir produção.

## Recursos Recomendados
- Artigos e libs de recomendação (implicit/Surprise).

---

# Desafio
**Enunciado:**  
Implemente um **recomendador item-item** com avaliação offline (prec@k) e relatório de resultados.

**Critérios de Avaliação (Rubrica):**
- [ ] Implementação correta (0–3)
- [ ] Avaliação adequada (0–3)
- [ ] Clareza/explicação (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook/código + README com métricas.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Faça **split temporal**.
- Defina **k** de negócio.
- Compare com **popularidade**.
- Documente **dados esparsos**.
- Pense em **latência**.

**Extensões (Opcional):**
- Protótipo de **serving** (FastAPI).
