# Pipelines de Dados: Batch e Stream

## Objetivos de Aprendizagem
- [ ] Diferenciar **batch vs stream**.
- [ ] Conhecer ferramentas: Hadoop/Spark/Flink, Airflow, Kafka/NiFi/Camel.
- [ ] Montar um fluxo mínimo orquestrado.

## Pré-requisitos
- Tópicos anteriores do mês.

## Conteúdo Essencial
- **Batch**: janelas, SLA, custo. **Stream**: latência, *exactly-once*, *state*.  
- **Orquestração** (Airflow) e **ingestão** (Kafka/NiFi/Camel).

## Exercício de Fixação (rápido)
- Esboce DAG simples (pseudocódigo) com 3 tarefas: ingestão → limpeza → gravação.

## Checklist de Verificação
- [ ] Sei diferenciar batch/stream.  
- [ ] Sei citar ferramentas apropriadas.  
- [ ] Sei descrever um DAG mínimo.

## Recursos Recomendados
- Docs Airflow, Spark, Kafka.

---

# Desafio
**Enunciado:**  
Projete um **DAG** (pseudocódigo) com agendamento, *retries* e alertas, além de um fluxo de streaming (Kafka) equivalente.

**Critérios de Avaliação (Rubrica):**
- [ ] DAG e políticas de execução (0–3)
- [ ] Stream com tópicos/partições (0–3)
- [ ] Observabilidade e falhas (0–2)
- [ ] Documentação clara (0–2)

**Entregáveis:**
- `dag.md` + `streaming.md` com descrições e decisões.

**Sugestão de Tempo:** 1–2h

**Dicas:**
- Defina **SLAs**.  
- Inclua **dead-letter**.  
- Logue **métricas**.  
- Simule **falhas**.  
- Planeje **reprocessamento**.

**Extensões (Opcional):**
- Comparativo custo/latência batch vs stream.
