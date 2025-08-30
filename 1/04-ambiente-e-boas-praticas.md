# Ambiente e Boas Práticas

## Objetivos de Aprendizagem
- [ ] Estruturar repositório para projetos de ML.
- [ ] Adotar **logging**, **lint**, **tests**.
- [ ] Automatizar tarefas simples.

## Pré-requisitos
- Git instalado; noções de pytest.

## Conteúdo Essencial
- **Layout** de projeto: `src/`, `tests/`, `data/`, `models/`.  
- **pre-commit**, **black/ruff**, **pytest** e cobertura.  
- **Makefile**/**scripts** para tarefas comuns.

### Exemplo
```bash
pip install pre-commit black ruff pytest pytest-cov
pre-commit install
```

## Exercício de Fixação (rápido)
- Configure `pre-commit` com `black` e `ruff`, e rode testes de exemplo.

## Checklist de Verificação
- [ ] Lint e testes rodando no commit.  
- [ ] Estrutura clara de pastas.  
- [ ] Scripts de automação prontos.

## Recursos Recomendados
- Documentação `pre-commit`, `pytest`.

---

# Desafio
**Enunciado:**  
Padronize um repositório de estudo com **pre-commit**, **tests**, **README** “Como rodar”.

**Critérios de Avaliação (Rubrica):**
- [ ] Hooks configurados (0–3)
- [ ] Testes cobrindo funções-chave (0–3)
- [ ] Organização e documentação (0–2)
- [ ] Execução simples (0–2)

**Entregáveis:**
- Arquivos de configuração, `tests/` e `README` curto.

**Sugestão de Tempo:** 1–2h

**Dicas:**
- Comece pelo **mínimo**.
- Automatize com `make`/scripts.
- Registre versões (`requirements.txt`).
- Inclua **.gitignore**.
- Use **badges** no README.

**Extensões (Opcional):**
- Pipeline simples de CI (GitHub Actions).
