# Testes, Empacotamento e Docker (básico)

## Objetivos de Aprendizagem
- [ ] Empacotar projeto com `pyproject.toml`.
- [ ] Escrever testes e medir cobertura.
- [ ] Dockerizar a aplicação (imagem simples).

## Pré-requisitos
- [Ambiente e Boas Práticas](../1/04-ambiente-e-boas-praticas.md).

## Conteúdo Essencial
- **Empacotamento**: layout, dependências.  
- **Testes**: `pytest`, `pytest-cov`.  
- **Docker**: `FROM python:3.12-slim`, `uvicorn` e *multi-stage* (opcional).

### Exemplo
```Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["uvicorn", "serve:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Exercício de Fixação (rápido)
- Gere relatório de cobertura (`pytest --cov`) e inclua badge no README.

## Checklist de Verificação
- [ ] Build do container sem erros.  
- [ ] Testes ≥ 80% cobertura.  
- [ ] Execução com `docker run` documentada.

## Recursos Recomendados
- Docs do `pytest` e `Docker`.

---

# Desafio
**Enunciado:**  
Entregue sua **ML API** conteinerizada, com testes e instruções para rodar localmente via Docker.

**Critérios de Avaliação (Rubrica):**
- [ ] Docker funcional e leve (0–3)
- [ ] Testes e cobertura (0–3)
- [ ] README claro (0–2)
- [ ] Scripts de automação (0–2)

**Entregáveis:**
- `Dockerfile`, `requirements.txt`, `tests/`, README com `docker build/run`.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Ignore arquivos grandes no build.  
- Use `.dockerignore`.  
- Valide variáveis de ambiente.  
- Exponha porta correta.  
- Gere **tag** versionada.

**Extensões (Opcional):**
- Pipeline de CI (GitHub Actions) para build/test.
