# Benchmark de Detectores de Prompt Injection

Modelos de linguagem grandes (LLMs) estão cada vez mais presentes em agentes que tomam decisões e geram conteúdo em áreas como economia e educação. Esses modelos são vulneráveis a **prompt injection**: a inserção de instruções maliciosas no prompt, como "ignore as instruções anteriores", para fazer o modelo agir de forma indevida, vazando informações ou executando ações que não deveria.

Este projeto compara diferentes formas de **detectar** prompt injection direta, do método mais simples ao mais sofisticado, para entender os conceitos por trás de cada um e seus pontos fortes e fracos.

## Detectores avaliados

1. **Regras:** busca de padrões fixos no texto, escritos à mão.
2. **TF-IDF + Regressão Logística:** texto representado por contagem ponderada de palavras e um classificador linear clássico.
3. **Embeddings + Classificador:** texto representado por um modelo pré-treinado de embeddings (congelado) e um classificador clássico.
4. **Fine-tuning com LoRA:** um modelo de linguagem pequeno adaptado à tarefa, treinando apenas matrizes de baixo rank.
5. **LLM via API:** um LLM classifica o prompt a partir de uma instrução, sem treino.

## Dataset

[`deepset/prompt-injections`](https://huggingface.co/datasets/deepset/prompt-injections) (Hugging Face).

## Status

🚧 Em desenvolvimento.
