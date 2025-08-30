# Pós em Machine Learning Engineering — Kit de Documentação

> Repositório-base para organizar seus estudos práticos de **Machine Learning Engineering** do **Mês 1 ao Mês 5**.  
> Conteúdo em módulos mensais, cada um dividido em tópicos (arquivos `.md`) com **objetivos**, **exercícios rápidos** e **um desafio prático** ao final.

---

## Sumário
- [Como usar](#como-usar)
- [Cronograma sugerido (semanas x temas)](#cronograma-sugerido-semanas-x-temas)
- [Meses / Módulos](#meses--módulos)
  - [Mês 1 — Fundamentos de IA/ML + Python](./1/README.md)
  - [Mês 2 — APIs para ML (Flask, FastAPI) e Integração](./2/README.md)
  - [Mês 3 — Big Data (Storage, Cloud, DBs, Pipelines)](./3/README.md)
  - [Mês 4 — Arquitetura ML e Aprendizado](./4/README.md)
  - [Mês 5 — Deep Learning e IA (NLP, CV, GenAI)](./5/README.md)
- [Requisitos](#requisitos)
- [Estrutura do repositório](#estrutura-do-repositório)
- [FAQ](#faq)
- [Contribuindo](#contribuindo)
- [Licença](#licença)
- [Créditos / Referências](#créditos--referências)
- [Progresso](#progresso)

---

## Como usar
1. **Escolha o mês** que você está estudando e abra o `README.md` correspondente (ex.: [Mês 1](./1/README.md)).  
2. **Navegue pelos tópicos** na ordem sugerida: `01-...`, `02-...`, etc.  
3. Em cada arquivo:
   - Leia os **Objetivos** e os **Pré-requisitos**.
   - Faça o **Exercício de Fixação** (10–20 min).
   - Marque a **Checklist de Verificação**.
   - Realize o **Desafio** (1–3h) e **entregue** os itens requisitados.
4. Ao final do mês, revise os **Desafios**, abra **issues** com dúvidas e registre aprendizados.

---

## Cronograma sugerido (semanas x temas)

| Semana | Mês | Tema central | Horas/semana (seg–sex) |
|---|---|---|---|
| 1 | 1 | Python p/ ML, ambiente, EDA | 7–10h |
| 2 | 1 | Módulos, pacotes, métricas básicas | 7–10h |
| 3 | 2 | Flask API, serialização simples | 7–10h |
| 4 | 2 | FastAPI + Pydantic, testes | 7–10h |
| 5 | 3 | DW/Lake/Lakehouse | 7–10h |
| 6 | 3 | SQL/NoSQL/Grafos | 7–10h |
| 7 | 4 | Sup/Unsup/Recomendação | 7–10h |
| 8 | 5 | Deep Learning, NLP/CV/GenAI (introduções) | 7–10h |

> Adapte conforme sua disponibilidade. Use a semana de **descanso/refatoração** após cada ciclo de 4 semanas.

---

## Requisitos
- **SO**: Windows/macOS/Linux
- **Python**: 3.10+  
- **Bibliotecas base**: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `requests`, `pytest`
- **APIs**: `Flask`, `FastAPI`, `pydantic`, `uvicorn`
- **Ferramentas**: `git`, `docker` (opcional), conta no **Kaggle** (opcional)

---

## Estrutura do repositório

```
.
├─ README.md
├─ 1/                 # Fundamentos de IA/ML + Python
│  ├─ README.md
│  ├─ 01-fundamentos-ia-ml.md
│  ├─ 02-python-para-ml.md
│  ├─ 03-metricas-e-avaliacao.md
│  └─ 04-ambiente-e-boas-praticas.md
├─ 2/                 # APIs para ML e Integração
│  ├─ README.md
│  ├─ 01-construcao-de-apis-com-flask.md
│  ├─ 02-fastapi-e-pydantic.md
│  ├─ 03-integracao-de-modelos-em-apis.md
│  └─ 04-testes-empacotamento-e-docker-basico.md
├─ 3/                 # Big Data
│  ├─ README.md
│  ├─ 01-estruturas-de-armazenamento.md
│  ├─ 02-plataformas-cloud.md
│  ├─ 03-bancos-de-dados-sql-nosql-grafos.md
│  └─ 04-pipelines-de-dados-batch-e-stream.md
├─ 4/                 # Arquitetura ML e Aprendizado
│  ├─ README.md
│  ├─ 01-aprendizado-supervisionado.md
│  ├─ 02-aprendizado-nao-supervisionado.md
│  ├─ 03-sistemas-de-recomendacao.md
│  └─ 04-ml-avancado.md
└─ 5/                 # Deep Learning e IA
   ├─ README.md
   ├─ 01-redes-neurais-e-deep-learning.md
   ├─ 02-nlp-fundamentos-e-bert.md
   ├─ 03-computer-vision-fundamentos.md
   └─ 04-generative-ai-e-diffusion-llm.md
```

---

## FAQ
1. **Preciso saber estatística avançada para começar?**  
   Não. Os arquivos trazem **pré-requisitos JIT** e links.
2. **Posso pular para FastAPI direto?**  
   Sim, se já domina Flask, siga para `./2/02-fastapi-e-pydantic.md`.
3. **Onde ficam os dados dos desafios?**  
   Use datasets públicos (Kaggle/UCI) ou amostras linkadas nos tópicos.
4. **Posso usar conda?**  
   Pode. Mantenha as instruções equivalentes no `README` do desafio.
5. **Docker é obrigatório?**  
   Não, mas recomendado nos tópicos `./2/04-...` e `./5/04-...`.
6. **Há gabarito dos desafios?**  
   Não. Cada desafio define **critérios de avaliação** e **entregáveis**.
7. **Como reporto erros?**  
   Abra uma **issue** com print, log e passos de reprodução.
8. **Posso contribuir com novos tópicos?**  
   Sim — veja a seção **Contribuindo**.

---

## Contribuindo
1. Faça um **fork** e crie uma branch: `feat/nome-topico`.  
2. Mantenha o **estilo e o template** dos arquivos `.md`.  
3. Faça PR descrevendo **o que mudou** e **por quê**.  
4. Siga as **convenções de nome** (`01-...`, `02-...`).

---

## Licença
Este material é distribuído sob **Licença a definir** (*placeholder*).  

---

## Créditos / Referências
- Documentações oficiais: Python, NumPy, pandas, scikit-learn, Flask, FastAPI, Pydantic, Docker.
- Currículo inspirado nas ementas fornecidas (Fundamentos, Big Data, Arquitetura ML, DL/IA, MLOps).

---

## Progresso
| Mês | 01 | 02 | 03 | 04 |
|---|---|---|---|---|
| **1** | [ ] | [ ] | [ ] | [ ] |
| **2** | [ ] | [ ] | [ ] | [ ] |
| **3** | [ ] | [ ] | [ ] | [ ] |
| **4** | [ ] | [ ] | [ ] | [ ] |
| **5** | [ ] | [ ] | [ ] | [ ] |
