# 🩻 Diagnóstico de Pneumonia por Raio-X com Deep Learning
### *Modelo de Deep Learning (CNN) para diagnóstico automático focado em HealthTech*

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white" alt="Matplotlib">
</p>

Este projeto aplica técnicas de **Visão Computacional** e **Deep Learning** para detectar a presença de pneumonia em radiografias de tórax. O objetivo é demonstrar como a Inteligência Artificial pode atuar como uma ferramenta de triagem para acelerar diagnósticos médicos e reduzir a sobrecarga em sistemas de saúde.

## 🚀 O Desafio e a Solução
Na rotina hospitalar, a análise ágil de exames de imagem é um dos maiores gargalos. Neste projeto, construí uma **Rede Neural Convolucional (CNN)** do zero para classificar matrizes de imagens médicas (raios-X) em duas categorias: `NORMAL` (pulmão saudável) e `PNEUMONIA` (pulmão infectado).

## 🧠 Arquitetura da Rede Neural (CNN)
O modelo foi desenvolvido com uma arquitetura sequencial focada na extração progressiva de características visuais:
1.  **Camada de Rescaling:** Normalização dos pixels de `0-255` para `0-1`, otimizando o processamento matemático.
2.  **Camadas de Convolução (Conv2D):** Três blocos de convolução (32, 64 e 64 filtros) combinados com `MaxPooling2D` para identificar texturas, bordas e opacidades características da infecção.
3.  **Flatten & Dense:** Achatamento da matriz resultante e passagem por uma rede densa tradicional.
4.  **Output Layer:** Um neurônio com função de ativação `Sigmoid` para a classificação binária final.
* **Total de Parâmetros Treináveis:** ~2.8 milhões.

## 📊 Resultados e Análise Técnica (O Fenômeno do Overfitting)
O modelo foi treinado por 5 épocas utilizando o otimizador Adam.
* **Acurácia no Treinamento:** 98,36%
* **Acurácia no Teste (Mundo Real):** 74,68%

![Gráficos de Resultados](graficos_resultados.png)

**Diagnóstico de Engenharia:**
A divergência entre a precisão do treinamento e do teste ilustra um caso clássico de **Overfitting**. Com quase 3 milhões de parâmetros analisando cerca de 5.000 imagens, o modelo apresentou alta memorização dos dados de treino, perdendo poder de generalização frente a imagens inéditas. Além disso, o conjunto de validação reduzido (16 imagens) gerou alta variância nas métricas.

## 🎯 Próximos Passos (Evolução da Arquitetura)
Como um projeto contínuo de aprimoramento em Data Science, os próximos passos incluem:
1.  **Data Augmentation:** Aplicar rotações e zoom nas imagens de treino para forçar o aprendizado de padrões, não de formatos exatos.
2.  **Transfer Learning:** Utilizar redes pré-treinadas (como *ResNet50* ou *VGG16*) para as camadas iniciais.
3.  **Early Stopping:** Interrupção automática do treinamento para prevenir o sobreajuste.

## 🛠️ Tecnologias Utilizadas
* **Python**, **TensorFlow / Keras**, **Matplotlib** e **Kaggle API**.

---
**Jean Carlos Barros da Mata**
*Engenheiro de Soluções Técnicas*
📧 [jeansol.dev@gmail.com](mailto:jeansol.dev@gmail.com) | 🔗 [LinkedIn](https://linkedin.com/in/jean-carlos-barros)
