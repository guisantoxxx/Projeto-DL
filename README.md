# YOLO aplicado à Detecção de Malária

Este repositório contém o código desenvolvido para o projeto da disciplina de **Aprendizado Profundo**, cujo objetivo foi **avaliar a capacidade de generalização da arquitetura YOLOv8** na tarefa de **detecção de células infectadas por malária**.  
O estudo envolve tanto o treinamento no dataset principal quanto a avaliação da generalização em um segundo dataset externo.

---

## 📘 Objetivos do Projeto

- Treinar a arquitetura **YOLOv8** em um dataset de células de malária.
- Avaliar desempenho, métricas e comportamento do modelo após otimização dos hiperparâmetros.
- Testar a **generalização** do modelo em um dataset diferente daquele utilizado no treino.
- Comparar resultados entre modelos otimizados e não otimizados.


## 🚀 Como Rodar o Projeto

### 1. **Treinamento e Busca de Hiperparâmetros**

Para executar o treinamento da arquitetura YOLOv8 no dataset principal, utilize o notebook: models/cnn-based-model/cnn_test.ipynb


Este notebook inclui:

- Configuração do modelo YOLOv8  
- Procedimentos de treinamento  
- Busca de hiperparâmetros (quando habilitada)  
- Salvamento dos melhores pesos  

---

### 2. **Avaliação do Melhor Modelo**

Após a otimização dos hiperparâmetros, os resultados podem ser analisados em: models/cnn-based-model/best_model_eval.ipynb


Este notebook contém:

- Carregamento dos melhores pesos  
- Avaliação detalhada (mAP, precision, recall, etc.)  
- Visualização das predições  
- Matriz de confusão

---

### 3. **Avaliação da Generalização**

Para verificar o desempenho do modelo em um **segundo dataset** — não utilizado no treinamento — execute: generalization_eval/eval.ipynb


Neste notebook você encontrará:

- Carregamento do modelo treinado  
- Inferência no dataset externo  
- Métricas de avaliação 
- Exemplos de acertos e falhas  
- Discussão sobre limites e comportamentos fora da distribuição  

---






