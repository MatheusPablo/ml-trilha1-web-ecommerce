# Projeto Final de ML: Trilha 1, Web e e-commerce

Projeto Final de Aprendizagem de Máquina, "Do Dado à Decisão" (Prof. Anthony Lins, 2026.2).

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatheusPablo/ml-trilha1-web-ecommerce/blob/main/notebooks/ML_EquipeXX_Trilha1_notebook.ipynb)

O notebook foi salvo **já executado**: todas as saídas, tabelas e gráficos aparecem direto no GitHub, sem precisar rodar.

## Integrantes

| Nome | RA | Papel principal |
|---|---|---|
| Bárbara Luiza Oliveira da Silva | 855654 | Setup, extração e qualidade inicial dos dados |
| Layza Nicolle Costa | 855207 | Qualidade dos dados, EDA, modelagem de regressão e documentação técnica |
| Matheus Pablo Oliveira | 855289 | Modelagem de classificação, avaliação estatística e apresentação |
| Vinicius Simas | (preencher) | Análise crítica dos resultados, validação e recomendações |

## Perguntas de negócio

- **Regressão, Online News Popularity (UCI 332, alvo `shares`):** quantas vezes um artigo será compartilhado, e quanto o modelo erra em compartilhamentos reais?
- **Classificação, Online Shoppers Purchasing Intention (UCI 468, alvo `Revenue`):** a sessão vai terminar em compra? A resposta orienta, em tempo real, quem recebe uma ação de conversão (cupom, chat).

## Resultados principais

| Problema | Modelo final | Resultado no teste |
|---|---|---|
| Regressão (`shares`) | Random Forest com alvo em `log1p` | MAE de 2.361 compartilhamentos, 1,43% melhor que o baseline (IC 95%: 0,78% a 2,18%). Erra mais nos artigos virais. |
| Classificação (`Revenue`) | Random Forest com limiar 0,20 (custo 5·FN + FP) | Recall de 83%, precisão de 54% e PR-AUC de 0,749. O custo dos erros é 35% menor que no limiar 0,5. |

## Como rodar

**No Google Colab:** clique no botão "Abrir no Colab" acima e use **Ambiente de execução → Executar tudo**.
- Antes de rodar, envie os dois CSVs de `data/raw/` para o painel de arquivos do Colab, dentro de uma pasta `data/raw/`. Assim o notebook não depende do servidor da UCI. Sem eles, o notebook baixa da UCI com limite de 60 s e até 3 tentativas.
- No Colab gratuito (2 núcleos), a execução completa leva cerca de 20 a 30 minutos.

**Localmente:**

```bash
python -m venv venv
venv\Scripts\activate          # Windows  (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt notebook
jupyter notebook notebooks/ML_EquipeXX_Trilha1_notebook.ipynb
```

O notebook lê as bases de `data/raw/` e grava as tratadas em `data/processed/`. Todas as etapas aleatórias usam `SEED = 42`. Numa máquina de 12 núcleos, a execução leva cerca de 7 minutos.

## Estrutura

```
├── data/
│   ├── raw/                  # bases originais da UCI, sem tratamento
│   └── processed/            # bases tratadas, dicionários de dados e diário de impactos
├── notebooks/
│   └── ML_EquipeXX_Trilha1_notebook.ipynb   # regressão e classificação, já executado
├── figuras_apresentacao/     # gráficos dos slides, gerados pela seção 11 do notebook
└── reports/
    ├── ML_EquipeXX_Trilha1_relatorio.pdf
    ├── ML_EquipeXX_Trilha1_registro_ia.xlsx
    ├── ML_EquipeXX_Trilha1_slides.pdf / .pptx   # 8 slides, apresentação de 5 min
    └── ML_EquipeXX_Trilha1_roteiro.pdf          # falas e tempos dos 4 integrantes
```

## Fontes dos dados

- [Online News Popularity](https://archive.ics.uci.edu/dataset/332/online+news+popularity) (UCI, CC BY 4.0)
- [Online Shoppers Purchasing Intention](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) (UCI, CC BY 4.0)
