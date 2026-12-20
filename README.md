<p align="center">
  <img src="assets/banner_copa_feminina_2027.png" alt="Copa do Mundo Feminina FIFA 2027 — Brasil" width="100%">
</p>

# Copa do Mundo Feminina FIFA 2027 — Simulação em R

Suíte modular em **R** (pronta para rodar no **Google Colab**, sem montar o Google Drive) para simular a **Copa do Mundo Feminina FIFA 2027** usando **Logística do Elo** (`escala_elo = 800`, `bonus_sede = 60`, `media_gols = 3`) e modelo de **Poisson** independente.

## Notebooks

| Notebook | Descrição | Abrir no Colab |
| :--- | :--- | :---: |
| `Gerar_Dados_Copa_Feminina_2027.ipynb` | Gera as duas planilhas de entrada (`tabela_mestra` e `tabela_jogos`) em CSV e Excel | [Abrir](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Gerar_Dados_Copa_Feminina_2027.ipynb) |
| `Simulacao_Copa_Feminina_2027_Didatica.ipynb` | Versão didática passo a passo (~115 Copas/s; 10.000 em 86,8 s; est. 100.000 em ~14 min 28 s) | [Abrir](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Didatica.ipynb) |
| `Simulacao_Copa_Feminina_2027_Otimizada.ipynb` | Motor vetorizado em Base R (~56.721 Copas/s; 1.000.000 em 17,63 s; est. 10.000.000 em ~2 min 56 s) | [Abrir](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Otimizada.ipynb) |
| `Simulacao_Copa_Feminina_2027_Super_Otimizada.ipynb` | Motor extremo em C++17 via `Rcpp` + OpenMP (~1.177.024 Copas/s; 10.000.000 em 8,50 s no Colab 2 threads; est. 1 bilhão em ~14 min 10 s) | [Abrir](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Super_Otimizada.ipynb) |
| `Simulacao_Copa_Feminina_2027_Ultra_Otimizada_GPU.ipynb` | Motor GPU nativo em CUDA C++17 (`nvcc` + `.C()`, A100: ~1.030.927.835 Copas/s; 1 bilhão em 0,970 s; est. 100 bilhões em ~1 min 37 s) | [Abrir](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Ultra_Otimizada_GPU.ipynb) |

## Comparativo de Desempenho

| Versão | Motor | Velocidade | Ganho | Tempo para 1 milhão | Tempo para 1 bilhão | Tempo para 1 trilhão |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| [**Didática**](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Didatica.ipynb) ([Drive](https://colab.research.google.com/drive/14xknVXK_p8qEmJLGoyUIccsA-RKPI5BZ)) | Base R (laço passo a passo) | 115 Copas/s | 1× | ~2 h 25 min | ~100 dias | ~275 anos |
| [**Otimizada**](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Otimizada.ipynb) ([Drive](https://colab.research.google.com/drive/19vXum_GLoFkt_lFhWJdbt30uKzecQgxJ)) | Base R (vetorizado) | 56.721 Copas/s | 492× | 17,6 s | ~4 h 54 min | ~204 dias |
| [**Super Otimizada**](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Super_Otimizada.ipynb) ([Drive](https://colab.research.google.com/drive/1dpUygRWAK04hUT61GV6rmBNmuFpjqKzO)) | C++17 (`Rcpp` + OpenMP, 2 vCPUs) | 1.177.024 Copas/s | 10.217× | ~0,85 s | ~14 min 10 s | ~9,8 dias |
| [**Ultra Otimizada GPU**](https://colab.research.google.com/github/ricardorocha86/copa-feminina-2027/blob/main/Simulacao_Copa_Feminina_2027_Ultra_Otimizada_GPU.ipynb) ([Drive](https://colab.research.google.com/drive/1o-aRCnVniARZ0ews6cxFuahU-ogRJ5to)) | CUDA C++17 (`nvcc` + GPU A100) | 1.030.927.835 Copas/s | 8.948.454× | ~1 ms | 0,97 s | ~16 min 10 s |

## Planilhas de entrada (leitura direta no R)

```r
url_base <- "https://raw.githubusercontent.com/ricardorocha86/copa-feminina-2027/main/"
selecoes <- read.csv(paste0(url_base, "tabela_mestra_copa_feminina_2027.csv"), fileEncoding = "UTF-8")
tabela_jogos <- read.csv(paste0(url_base, "tabela_jogos_copa_feminina_2027.csv"), fileEncoding = "UTF-8")
```

- **Tabela mestra (32 seleções):** https://raw.githubusercontent.com/ricardorocha86/copa-feminina-2027/main/tabela_mestra_copa_feminina_2027.csv
- **Tabela de jogos (64 partidas):** https://raw.githubusercontent.com/ricardorocha86/copa-feminina-2027/main/tabela_jogos_copa_feminina_2027.csv

## Arquivos gerados

- `tabela_mestra_copa_feminina_2027.csv` / `.xlsx`
- `tabela_jogos_copa_feminina_2027.csv` / `.xlsx`
- `planilha_simulacoes_copa_feminina_2027.csv` / `.xlsx` (10.000 simulações, `Simulacao_Copa_Feminina_2027_Didatica.ipynb`)
- `planilha_simulacoes_1M_copa_feminina_2027.csv` / `.xlsx` (1.000.000 de simulações, `Simulacao_Copa_Feminina_2027_Otimizada.ipynb`)
- `planilha_simulacoes_10M_copa_feminina_2027.csv` / `.xlsx` (gerados ao executar `Simulacao_Copa_Feminina_2027_Super_Otimizada.ipynb` no Colab)
- `planilha_simulacoes_1B_copa_feminina_2027.csv` / `.xlsx` (gerados ao executar `Simulacao_Copa_Feminina_2027_Ultra_Otimizada_GPU.ipynb` na GPU A100 do Colab)

## Referências

- Hvattum, L. M., & Arntzen, H. (2010). *Using ELO ratings for match result prediction in association football*. International Journal of Forecasting, 26(3), 460–470. DOI: https://doi.org/10.1016/j.ijforecast.2009.10.002 — [PDF local](artigos/hvattum_arntzen_2010_elo_football.pdf)
