# detecao-pneumonia-cnn
Modelo de Deep Learning (CNN) para diagnóstico automático de pneumonia em radiografias de tórax. Projeto prático focado na intersecção entre Dados e HealthTech.

# 🩻 Diagnóstico de Pneumonia por Raio-X com Deep Learning

Este projeto aplica técnicas de **Visão Computacional** e **Deep Learning** para detectar a presença de pneumonia em radiografias de tórax. O objetivo é demonstrar como a Inteligência Artificial pode atuar como uma ferramenta de triagem para acelerar diagnósticos médicos e reduzir a sobrecarga em sistemas de saúde (HealthTech).

## 🚀 O Desafio e a Solução
Na rotina hospitalar, a análise ágil de exames de imagem é um dos maiores gargalos. Neste projeto, construí uma **Rede Neural Convolucional (CNN)** do zero para classificar matrizes de imagens médicas (raios-X) em duas categorias: `NORMAL` (pulmão saudável) e `PNEUMONIA` (pulmão infectado).

## 🛠️ Tecnologias Utilizadas
* **Python** (Linguagem base)
* **TensorFlow / Keras** (Construção e treinamento da Rede Neural)
* **Matplotlib** (Visualização de dados e métricas de avaliação)
* **Kaggle API** (Integração e extração de dados em nuvem via Google Colab)

## 🧠 Arquitetura da Rede Neural (CNN)
O modelo foi desenvolvido com uma arquitetura sequencial focada na extração progressiva de características visuais:
1. **Camada de Rescaling:** Normalização dos pixels de `0-255` para `0-1`, otimizando o processamento matemático.
2. **Camadas de Convolução (Conv2D):** Três blocos de convolução (32, 64 e 64 filtros) combinados com `MaxPooling2D` para identificar texturas, bordas e opacidades características da infecção bacteriana/viral.
3. **Flatten & Dense:** Achatamento da matriz resultante e passagem por uma rede densa tradicional.
4. **Output Layer:** Um neurônio com função de ativação `Sigmoid` para entregar a probabilidade final (classificação binária).
* **Total de Parâmetros Treináveis:** ~2.8 milhões.

## 📊 Resultados e Análise Técnica (O Fenômeno do Overfitting)
O modelo foi treinado por 5 épocas utilizando o otimizador Adam. 
* **Acurácia no Treinamento:** 98,36%
* **Acurácia no Teste (Mundo Real):** 74,68%

*(Insira aqui as imagens dos gráficos de Acurácia e Loss que geramos no Colab)*

**Diagnóstico de Engenharia:**
A divergência entre a precisão do treinamento e do teste ilustra um caso clássico de **Overfitting**. Com quase 3 milhões de parâmetros matemáticos analisando um dataset de cerca de 5.000 imagens, o modelo apresentou uma capacidade de memorização altíssima dos dados de treino, mas perdeu parte do seu poder de generalização ao enfrentar imagens inéditas de hospitais e equipamentos diferentes. Além disso, o conjunto de validação padrão deste dataset possui apenas 16 imagens, gerando alta variância nas métricas intermediárias.

## 🎯 Próximos Passos (Evolução da Arquitetura)
Como um projeto contínuo de aprimoramento em Data Science, os próximos passos para elevar a precisão técnica deste modelo para a casa dos 90%+ no teste incluem:
1. **Data Augmentation:** Aplicar pequenas rotações, zoom e espelhamento nas imagens de treino para forçar o modelo a aprender o padrão da doença, e não o formato exato da foto.
2. **Transfer Learning:** Substituir as camadas convolucionais iniciais por uma rede pré-treinada robusta (como *ResNet50* ou *VGG16*).
3. **Early Stopping:** Implementar interrupção automática do treinamento assim que a curva de validação começar a cair, prevenindo o sobreajuste.

---
*Projeto desenvolvido como parte do aprimoramento técnico em Inteligência Artificial e Ciência de Dados, unindo a base sólida da Engenharia de Computação com aplicações de alto impacto social.*
