# Plataformas Cloud (Databricks, AWS Glue/Athena/SQS/Firehose)

## Objetivos de Aprendizagem
- [ ] Entender o papel de Databricks e serviços AWS citados.
- [ ] Mapear integrações típicas para ML.

## Pré-requisitos
- Noções de cloud.

## Conteúdo Essencial
- **Databricks**: notebooks, clusters, Delta.  
- **AWS**: Glue (ETL), Athena (SQL em S3), SQS/Firehose (mensageria/ingestão).

## Exercício de Fixação (rápido)
- Descreva um fluxo S3 → Glue → Delta/Parquet → Athena para consulta.

## Checklist de Verificação
- [ ] Sei posicionar cada serviço.  
- [ ] Sei esboçar custos/limites.  
- [ ] Sei descrever segurança mínima.

## Recursos Recomendados
- Docs oficiais AWS/Databricks.

---

# Desafio
**Enunciado:**  
Projete um **pipeline serverless** (esboço) para ingerir JSON em tempo quase real e disponibilizar consulta SQL.

**Critérios de Avaliação (Rubrica):**
- [ ] Escolha coerente de serviços (0–3)
- [ ] Escalabilidade e resiliência (0–3)
- [ ] Segurança e custos (0–2)
- [ ] Observabilidade mínima (0–2)

**Entregáveis:**
- `pipeline.md` com diagrama e tabela de decisões.

**Sugestão de Tempo:** 1–2h

**Dicas:**
- Inclua **dead-letter**.
- Defina **particionamento**.
- Logs/metrics desde o dia 1.
- **Tags** para custos.
- Regra de **reprocessamento**.

**Extensões (Opcional):**
- Alternativa com Databricks Jobs.
