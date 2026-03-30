# Projeto: Deteccao e Reconhecimento Facial (TensorFlow)

Este projeto implementa:
- Rede de deteccao facial pre-treinada (OpenCV DNN SSD)
- Rede de classificacao no TensorFlow/Keras (MobileNetV2)
- Reconhecimento de multiplas faces em tempo real
- Captura de dataset via webcam
- Avaliacao com acuracia e matriz de confusao

## 1) Instalar dependencias

No terminal, dentro da pasta do projeto:

```bash
pip install -r requirements.txt
```

## 2) Capturar dataset automaticamente (opcional e recomendado)

Exemplo para capturar 80 imagens da pessoa "ana":

```bash
python main capture --person ana --num-images 80
```

Isso gera arquivos em:

```text
dataset/
  ana/
    ana_0001.jpg
    ana_0002.jpg
```

Repita para cada pessoa (nome diferente em `--person`).

## 3) Estrutura de dados para treino

Formato esperado:

```text
dataset/
  pessoa_1/
    img1.jpg
    img2.jpg
  pessoa_2/
    img1.jpg
    img2.jpg
```

Quanto mais fotos por pessoa, melhor (ideal: 30+ por classe, com variacoes de angulo e iluminacao).

## 4) Treinar o classificador

```bash
python main train --dataset-dir dataset --output-dir artifacts --epochs 10 --image-size 160
```

Arquivos gerados:
- `artifacts/face_classifier.keras`
- `artifacts/labels.json`

## 5) Rodar reconhecimento em tempo real (webcam)

```bash
python main realtime --model-path artifacts/face_classifier.keras --labels-path artifacts/labels.json
```

O detector de faces e baixado automaticamente na primeira execucao para `artifacts/face_detector`.

## 6) Rodar em imagem ou video para demonstracao

Imagem:

```bash
python main media --source exemplos/foto.jpg --output exports/foto_saida.jpg --show-window
```

Video:

```bash
python main media --source exemplos/video.mp4 --output exports/video_saida.mp4
```

## 7) Avaliar modelo e gerar metricas

```bash
python main evaluate --dataset-dir dataset --output-dir artifacts/evaluation
```

Arquivos de saida:
- `artifacts/evaluation/metrics.json`
- `artifacts/evaluation/confusion_matrix.csv`

## 8) Publicar no GitHub sem vazar dados

Este projeto ja inclui `.gitignore` para bloquear:
- `dataset/`
- `artifacts/`
- `captures/`
- `.env`

Antes de publicar, siga [PRIVACY_CHECKLIST.md](PRIVACY_CHECKLIST.md).

## Ajustes uteis

- `--det-threshold 0.60`: limiar da deteccao
- `--cls-threshold 0.70`: limiar para aceitar a classe; abaixo disso vira `Unknown`
- `--camera-index 0`: indice da webcam

Exemplo:

```bash
python main realtime --camera-index 0 --det-threshold 0.55 --cls-threshold 0.75
```

## Observacoes para o relatorio

- Deteccao: SSD face detector pre-treinado (OpenCV DNN)
- Classificacao: Transfer learning com MobileNetV2 no TensorFlow
- Resultado: deteccao e reconhecimento de mais de uma face no mesmo frame
