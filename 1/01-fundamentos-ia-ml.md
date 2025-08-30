# Fundamentos de IA e Machine Learning

## Objetivos de Aprendizagem
- [ ] Diferenciar IA, ML, DL e casos de uso.
- [ ] Entender por que engenheiros de ML precisam de **APIs**.
- [ ] Mapear o ciclo de vida: dados → treino → avaliação → **serving**.

## Pré-requisitos
- Noções de programação.  
- Leitura rápida: [./2/01-construcao-de-apis-com-flask.md](../2/01-construcao-de-apis-com-flask.md) (motivação).

## Conteúdo Essencial
- **IA x ML x DL** — definições e exemplos do mundo real.  
- **Ciclo de ML**: coleta, limpeza, *feature engineering*, treino, avaliação, versionamento, **deploy** e **monitoramento**.  
- **Por que APIs?** Para **expor** modelos, escalar, versionar e integrar com sistemas.

### Exemplo simples
```python
# pseudo-pipeline (didático)
X, y = carregar_dados_csv("dados.csv")
modelo = treinar_logistic_regression(X, y)
salvar_modelo(modelo, "model.pkl")
# Em produção, um endpoint /predict carregará model.pkl e responderá JSON
```

## Exercício de Fixação (rápido)
- Em 10–20 min, escreva **5 casos de uso** de ML na sua empresa e **qual métrica** faria sentido para cada um.

## Checklist de Verificação
- [ ] Sei explicar IA x ML x DL.  
- [ ] Sei listar as etapas do ciclo de ML.  
- [ ] Entendo por que **APIs** são necessárias no serving.

## Recursos Recomendados
- Documentação scikit-learn (visão geral).  
- Artigos introdutórios de MLOps (Google/Thoughtworks).

---

# Desafio
**Enunciado:**  
Crie um **mapa de ciclo de vida** para um caso de uso real (ex.: previsão de cancelamento). Inclua dados, features, modelo candidato, métrica, estratégia de validação, estratégia de API e de monitoramento.

**Critérios de Avaliação (Rubrica):**
- [ ] Cobertura do ciclo (0–3)
- [ ] Consistência das escolhas (0–3)
- [ ] Clareza do fluxo e riscos (0–2)
- [ ] Reprodutibilidade do artefato (0–2)

**Entregáveis:**
- Um **diagrama** (pode ser Markdown + ASCII) e um `README` curto explicando decisões.

**Sugestão de Tempo:** 1–2h

**Dicas:**
- Comece do **problema de negócio**.
- Defina **métrica-alvo** cedo.
- Pense no **consumo via API**.
- Liste **riscos de dados** (vieses, *drift*).
- Esboce monitoramento mínimo.

**Extensões (Opcional):**
- Proponha duas métricas alternativas e compare trade-offs.
