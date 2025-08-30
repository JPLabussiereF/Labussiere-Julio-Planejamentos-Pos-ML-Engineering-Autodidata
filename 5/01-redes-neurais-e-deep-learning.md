# Redes Neurais e Deep Learning

## Objetivos de Aprendizagem
- [ ] Entender MLP, **CNN** e **RNN** (visão geral).
- [ ] Aplicar **regularização** e **transfer learning**.
- [ ] Conhecer **GANs** e monitoramento de *drift* de parâmetros.

## Pré-requisitos
- Python + NumPy/pandas; noções de gradiente.

## Conteúdo Essencial
- **Arquiteturas** básicas e funções de ativação.  
- **Otimizadores**, *early stopping*, *data augmentation*.  
- **Transfer learning** em visão (ex.: ResNet pré-treinada).

## Exercício de Fixação (rápido)
- Fine-tune de um **classificador de imagens** com poucas amostras (dataset pequeno).

## Checklist de Verificação
- [ ] Sei montar um MLP simples.  
- [ ] Sei usar pré-treino.  
- [ ] Sei evitar overfitting básico.

## Recursos Recomendados
- Documentações PyTorch/TensorFlow/Keras.

---

# Desafio
**Enunciado:**  
Implemente um **classificador de imagens** por *transfer learning* e reporte acurácia/F1 com matriz de confusão.

**Critérios de Avaliação (Rubrica):**
- [ ] Pipeline correto e treinável (0–3)
- [ ] Métricas e plots (0–3)
- [ ] Organização e reprodutibilidade (0–2)
- [ ] Clareza da explicação (0–2)

**Entregáveis:**
- Notebook/código + pesos salvos (se possível) + README.

**Sugestão de Tempo:** 1–3h

**Dicas:**
- Congele camadas iniciais.
- Use **augmentação**.
- Monitore **overfitting**.
- Salve **seed**.
- Use **GPU** se disponível.

**Extensões (Opcional):**
- Experimento com **GAN** simples (MNIST/CIFAR).
