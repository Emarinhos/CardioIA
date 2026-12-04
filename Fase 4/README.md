# CardioIA — Fase 4: Coração em Imagens (Diagnóstico com Visão Computacional)

A Fase 4 leva o CardioIA para a imagem. A ideia é ler exames simulados de ECG, preparar o material para treino e ensinar redes a separar padrões: traçado normal, batimento anormal, infarto e histórico de infarto. O pipeline começa no pré-processamento, passa por uma CNN treinada do zero e por transfer learning com ResNet50, e fecha num protótipo no próprio notebook: o usuário envia uma imagem e vê a classe prevista com a confiança do modelo. É visão computacional aplicada a cardiologia simulada — apoio à leitura, não substituto de avaliação clínica.

## Estrutura

```text
Fase 4/
├── README.md
├── CardioIA_Parte1_2_Pre_processamento_e_Classificacao.ipynb
├── Relatorio_Parte_1.docx
├── Relatorio_Parte_2.docx
└── Prints/
    ├── matriz_confusao_cnn.png
    ├── matriz_confusao_fe.png
    ├── matriz_confusao_ft.png
    └── comparacao_metricas_2x2.png
```

O notebook único cobre as Partes 1 e 2. Os relatórios curtos documentam as escolhas de cada etapa. Os prints guardam as matrizes de confusão e o painel de comparação das métricas.

## Parte 1 — Pré-processamento e organização das imagens

**Dataset.** Imagens públicas de ECG do [Mendeley Data](https://data.mendeley.com/) (`ecg_mendeley.zip`, cerca de 200 MB). No Colab, o notebook procura o zip em `MyDrive/CardioIA/`; se não achar, baixa pelo link público ou aceita upload manual. Quatro classes: `normal`, `batimento_anormal`, `infarto` e `historico_infarto` — **928** imagens no total (JPEG, resolução original típica 2213×1572).

**Pipeline.** Cada imagem abre em RGB, redimensiona para **224×224** e entra nos arrays `X` (uint8, 0–255) e `y` (rótulo). A divisão é estratificada com semente **42**: **70%** treino (649), **15%** validação (139) e **15%** teste (140). Os arrays ficam gravados em `/content/processado` para a Parte 2.

**Normalização por modelo.** A CNN do zero usa divisão por 255 (faixa 0–1). VGG16 e ResNet50 usam o `preprocess_input` do ImageNet, sem alterar os arrays originais em 0–255. Uma célula compara original e redimensionada por classe, para conferir se o traçado do ECG continua legível.

O relato das etapas e das justificativas está em [Relatorio_Parte_1.docx](Relatorio_Parte_1.docx).

## Parte 2 — Classificação com CNN e transferência de aprendizado

Três abordagens no mesmo notebook, todas com Softmax de 4 classes, EarlyStopping na validação e avaliação no conjunto de teste (acurácia, precision, recall, F1 e matriz de confusão).

### CNN do zero

Conv → Pool → Dropout → Dense, pesos aleatórios, até 15 épocas. Acurácia no teste: **86,43%**.

![Matriz de confusão — CNN do zero](Prints/matriz_confusao_cnn.png)

*Matriz de confusão no conjunto de teste — CNN treinada do zero.*

### Feature extraction (ResNet50)

Base ImageNet congelada; só a cabeça de classificação treina. Acurácia no teste: **77,86%**.

![Matriz de confusão — Feature extraction](Prints/matriz_confusao_fe.png)

*Matriz de confusão no conjunto de teste — ResNet50 com feature extraction.*

### Fine-tuning leve (ResNet50)

Descongela as últimas camadas a partir do modelo de feature extraction. Acurácia no teste: **94,29%**.

![Matriz de confusão — Fine-tuning](Prints/matriz_confusao_ft.png)

*Matriz de confusão no conjunto de teste — ResNet50 com fine-tuning leve.*

### Comparação dos três modelos

O fine-tuning ficou à frente nas quatro métricas (acurácia, precisão, recall e F1 macro). O ganho clínico mais claro está em `historico_infarto`: os falsos negativos para `normal` caíram de 10 (feature extraction) para 2 após o fine-tuning.

![Comparação das métricas no teste](Prints/comparacao_metricas_2x2.png)

*Painel 2×2: acurácia, precisão, recall e F1 (macro) no teste — CNN, feature extraction e fine-tuning.*

**Protótipo.** No final do notebook, `files.upload()` recebe uma imagem de ECG. O pré-processamento é o mesmo da Parte 1 (RGB, 224×224, `preprocess_input` do ResNet50). A predição usa o modelo de fine-tuning e mostra a classe do `label_map` com a confiança.

O relato da Parte 2 está em [Relatorio_Parte_2.docx](Relatorio_Parte_2.docx).

## Como executar

O fluxo foi pensado para o **Google Colab** (GPU recomendada).

1. Abra [CardioIA_Parte1_2_Pre_processamento_e_Classificacao.ipynb](CardioIA_Parte1_2_Pre_processamento_e_Classificacao.ipynb) no Colab.
2. Execute as células da Parte 1: dataset (Drive, download ou upload), inventário das classes, redimensionamento, split e normalização.
3. Execute as células da Parte 2: CNN do zero, ResNet50 (feature extraction e fine-tuning), métricas, comparação e protótipo de upload.
4. Os prints podem ser gerados de novo na seção de salvamento ou conferidos em [Prints/](Prints/).

Dependências principais no ambiente do Colab: TensorFlow/Keras, NumPy, pandas, Matplotlib, seaborn, Pillow e scikit-learn.

## Equipe

- Everton Marinho Souza (RM 568137)
- Felipe de Souza Lourenço (RM 567521)
- Matheus Ribeiro Martelletti (RM 566767)
- Júlia Gutierres Fernandes Souza (RM 568296)
