# Estruturas de Armazenamento (DW, Data Lake, Lakehouse)

## Objetivos de Aprendizagem
- [ ] Diferenciar **DW**, **Data Lake** e **Lakehouse**.
- [ ] Mapear quando usar cada arquitetura.
- [ ] Relacionar escolhas a casos de ML.

## Pré-requisitos
- Conceitos básicos de dados.

## Conteúdo Essencial
- **DW** (modelo relacional, BI) vs **Lake** (arquivos brutos) vs **Lakehouse** (Delta/Iceberg).  
- Custos, governança, performance e **linhagem**.

## Exercício de Fixação (rápido)
- Para um caso de previsão de demanda, proponha qual estrutura usar e **por quê**.

## Checklist de Verificação
- [ ] Sei explicar diferenças e trade-offs.  
- [ ] Sei apontar implicações para ML/ETL.  
- [ ] Sei mapear riscos de governança.

## Recursos Recomendados
- Materiais oficiais Databricks/Delta, Iceberg, BigQuery/Redshift.

---

# Desafio
**Enunciado:**  
Desenhe uma **arquitetura mínima** (Markdown + diagrama ASCII) com *landing*, *bronze*, *silver*, *gold*, citando formatos e partições.

**Critérios de Avaliação (Rubrica):**
- [ ] Correção do fluxo e camadas (0–3)
- [ ] Justificativas de formato/partição (0–3)
- [ ] Governança e custos (0–2)
- [ ] Clareza do diagrama (0–2)

**Entregáveis:**
- Arquivo `arquitetura.md` com o diagrama e decisões.

**Sugestão de Tempo:** 1–2h

**Dicas:**
- Pense em **evolução** do esquema.
- Considere **zonas** de dados.
- Liste **SLAs**.
- Defina **catálogo/metastore**.
- Esboce **retenção**.

**Extensões (Opcional):**
- Comparar Delta vs Iceberg na sua hipótese.
