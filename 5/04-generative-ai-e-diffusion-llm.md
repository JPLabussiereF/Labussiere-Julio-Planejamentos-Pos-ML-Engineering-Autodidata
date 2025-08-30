# Generative AI: Attention, Diffusion e LLMs

## Objetivos de Aprendizagem
- [ ] Entender **Attention** (alto nível) e arquiteturas generativas.
- [ ] Conhecer **Diffusion** (imagens) e **LLMs** (texto).
- [ ] Discutir **containers/monitoramento** em produção (noções).

## Pré-requisitos
- Conceitos DL e NLP básicos.

## Conteúdo Essencial
- **Transformers** e atenção.  
- **Diffusion** (pipeline conceitual).  
- **LLMs**: *prompting* básico, limitações e ética.

## Exercício de Fixação (rápido)
- Escreva 5 **prompts** e avalie sua clareza/segurança.

## Checklist de Verificação
- [ ] Sei descrever atenção.  
- [ ] Sei explicar *diffusion* em alto nível.  
- [ ] Sei limites e riscos de LLM.

## Recursos Recomendados
- Papers/tutoriais introdutórios (HuggingFace, OpenAI, Stability).

---

# Desafio
**Enunciado:**  
Crie um **mini-demo**: escolha **texto** (LLM) ou **imagem** (diffusion) e entregue um **notebook** com inferência e um **endpoint** FastAPI simplificado.

**Critérios de Avaliação (Rubrica):**
- [ ] Pipeline funcional (0–3)
- [ ] Segurança básica (limites de entrada) (0–3)
- [ ] Documentação e exemplos (0–2)
- [ ] Reprodutibilidade (0–2)

**Entregáveis:**
- Notebook, `app.py` (FastAPI), instruções de execução.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Use **amostras pequenas**.  
- Logue **tempo de resposta**.  
- Limite **tamanho de entrada**.  
- Documente **dependências**.  
- Forneça **exemplos** prontos.

**Extensões (Opcional):
- Conteinerizar e comparar latência CPU/GPU (se disponível).
