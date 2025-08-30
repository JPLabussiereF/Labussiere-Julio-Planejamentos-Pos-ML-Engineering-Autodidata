# Python para ML

## Objetivos de Aprendizagem
- [ ] Configurar `venv`, estruturar projeto e pacotes.
- [ ] Manipular dados com `numpy` e `pandas`.
- [ ] Ler/gravar arquivos e requests simples.

## Pré-requisitos
- Python 3.10+, `git` instalado.

## Conteúdo Essencial
- **Ambiente** (`python -m venv .venv`, `pip install -r requirements.txt`)  
- **NumPy**: vetores, *broadcasting*. **Pandas**: `read_csv`, `groupby`, `merge`.  
- **Módulos/pacotes**: `__init__.py`, organização em `src/`.

### Exemplo
```bash
python -m venv .venv && source .venv/bin/activate  # Win: .venv\Scripts\activate
pip install numpy pandas scikit-learn
```

## Exercício de Fixação (rápido)
- Carregue um CSV, compute **média**, **mediana** e **desvio** de uma coluna e salve em `out/estatisticas.json`.

## Checklist de Verificação
- [ ] Sei criar e ativar `venv`.  
- [ ] Sei carregar e manipular um CSV.  
- [ ] Sei salvar resultados em JSON.

## Recursos Recomendados
- Docs: Python, NumPy, pandas (seções “Getting started”).

---

# Desafio
**Enunciado:**  
Monte um **pacote** `ml_utils` com funções de EDA (resumo de colunas, valores faltantes, gráficos simples via `matplotlib`).

**Critérios de Avaliação (Rubrica):**
- [ ] Pacote instalável (0–3)
- [ ] Funções corretas e testadas (0–3)
- [ ] Organização `src/` + docstrings (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Pasta `src/ml_utils/` + `pyproject.toml`/`setup.cfg`, exemplos em `examples/`.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Comece pelo **sumário descritivo** (`df.describe()`).
- Padronize **logs**.
- Use **type hints**.
- Crie **tests** simples (pytest).
- Inclua **notebook** de demonstração.

**Extensões (Opcional):**
- Publicar o pacote em um registry privado/teste.
