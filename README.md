# 🔢 Esteira de Machine Learning — Optical Handwritten Digits

| Campo | Detalhe |
|---|---|
| **Aluno** | Gabriel Xavier Oliveira |
| **Professor** | Leonardo Villani |
| **Prazo** | 27 de maio de 2026 |
| **Disciplina** | Inteligência Artificial |
| **Algoritmo** | XGBoost Classifier |
| **Dataset** | Optical Handwritten Digits — UCI / sklearn |

---

## 📋 Sobre o Projeto

Esteira completa de Machine Learning para **reconhecer dígitos manuscritos (0 a 9)** a partir de imagens 8×8 pixels — cada imagem é representada por 64 valores de intensidade de pixel.

| Info | Detalhe |
|---|---|
| **Amostras** | 1.797 |
| **Features** | 64 (pixels de imagem 8×8) |
| **Classes** | 10 — dígitos `0` a `9` |
| **Acurácia esperada** | ~95–98% |

---

## 🗂️ Estrutura do Projeto

```
digits_gabriel_xavier/
├── notebook_digits_gabriel_xavier.ipynb   ← notebook principal
└── README.md                              ← este arquivo
```

> Os arquivos gerados ao executar o notebook:
> - `eda_digits.png` — exemplos visuais dos dígitos + distribuição de classes
> - `matriz_confusao_digits.png` — matriz 10×10 (um por dígito)
> - `feature_importance_digits.png` — top 20 pixels + heatmap 8×8 de importância

---

## ▶️ Como Rodar

### Opção 1 — Google Colab (recomendado, sem instalar nada)

```
1. Acesse https://colab.research.google.com/
2. Clique em "Arquivo" → "Fazer upload de notebook"
3. Selecione: notebook_digits_gabriel_xavier.ipynb
4. Clique em "Ambiente de execução" → "Executar tudo"  (Ctrl+F9)
5. Aguarde ~1–2 minutos (dataset maior: 1.797 amostras)
6. Os gráficos aparecem inline e são salvos automaticamente
```

### Opção 2 — Execução local (Jupyter / VS Code)

**Pré-requisitos:**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

**Rodar:**
```bash
# Na pasta do projeto:
jupyter notebook notebook_digits_gabriel_xavier.ipynb

# Dentro do Jupyter:
# Clique em "Kernel" → "Restart & Run All"
```

---

## 🔄 Pipeline Executado

```
Etapa 1  →  Instalação das bibliotecas
Etapa 2  →  Importações
Etapa 3  →  Carregamento dos dados (sklearn — sem download)
Etapa 4  →  Exploração (EDA): shape, describe, nulos, distribuição
Etapa 5  →  Visualizações EDA: grid de imagens dos dígitos + distribuição das classes
Etapa 6  →  Limpeza: duplicatas e valores nulos
Etapa 7  →  Separação X (64 pixels) e y (dígito 0–9)
Etapa 8  →  Divisão: 60% Treino | 20% Validação | 20% Teste
Etapa 9  →  Treinamento XGBClassifier
Etapa 10 →  Avaliação no conjunto de Validação
Etapa 11 →  Avaliação no conjunto de Teste
Etapa 12 →  Matriz de Confusão 10×10 (absoluta e percentual)
Etapa 13 →  Importância dos Pixels (top 20 + heatmap 8×8)
Etapa 14 →  Resumo final
```

---

## 📦 Bibliotecas

| Biblioteca | Uso |
|---|---|
| `pandas` | Manipulação dos dados |
| `numpy` | Operações numéricas e reshape do grid |
| `matplotlib` | Geração de gráficos e visualização dos dígitos |
| `seaborn` | Matriz de confusão e heatmaps |
| `scikit-learn` | Dataset, divisão e métricas |
| `xgboost` | Modelo de classificação |

---

## 📊 Resultados Esperados

```
Acurácia Validação : ~95–98%
Acurácia Teste     : ~95–98%

Classes classificadas:
  0, 1, 2, 3, 4, 5, 6, 7, 8, 9  (dígitos manuscritos)
```

---

## 📬 Contato

**Gabriel Xavier Oliveira**
