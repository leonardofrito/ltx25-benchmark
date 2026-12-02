# LTX-2.5 22B Distilled — Benchmark (INT8 vs W4A8 vs Q4_K_M vs Q2_K)

👉 **[Abrir Comparador Interativo com Vídeos Sincronizados (GitHub Pages)](https://leonardofrito.github.io/ltx25-benchmark/)**

Comparativo automatizado de velocidade (**Cold vs Hot**) e qualidade audiovisual rodando localmente no **ComfyUI** em uma **NVIDIA GeForce RTX 3080 Ti (12 GB VRAM · 32 GB RAM)**.

- **Resolução / Duração**: `1280×704` (720p 16:9) · `5s` (`121` frames @ `24 fps`)
- **Pipeline**: Two-Stage Distilled (8 steps + Spatial Upscaler x2 + 3 steps, `euler_ancestral`)
- **Metodologia**: VRAM limpa (`/free`) antes de cada modelo → 1 vídeo *warmup (cold)* descartado da média → 5 testes *hot* com seeds idênticas (3 Texto→Vídeo + 2 Imagem→Vídeo com imagens 720p geradas no Qwen Image 2.1).

## Resumo dos Resultados

| Modelo | Text Encoder | Tamanho | Warmup Cold | Média Hot (5 vídeos) | Speedup vs INT8 |
| --- | --- | ---: | ---: | ---: | ---: |
| **W4A8** | Gemma 4 12B W4A8 | 11.66 GB | 72.8s | **66.6s** | **1.21x** |
| **INT8** (Oficial) | Gemma 4 12B INT8 | 20.03 GB | 106.0s | **80.4s** | 1.00x |
| **Q2_K GGUF** (Unsloth) | Gemma 4 12B W4A8 | 7.88 GB | 127.5s | **180.2s** | 0.45x |
| **Q4_K_M GGUF** (Unsloth) | Gemma 4 12B W4A8 | 12.65 GB | 345.9s | **553.2s** | 0.15x |

## Arquivos
- `index.html` — Comparador interativo 4-up com áudio selecionável e gráficos Cold vs Hot
- `benchmark_results.csv` / `benchmark_results.json` / `benchmark_report.md` — Dados brutos e relatório completo
- `INT8/`, `W4A8/`, `Q4/`, `Q2/` — Todos os 20 vídeos finais com tempo de geração no nome do arquivo
- `_imagens_referencia/` — Imagens 720p geradas no Qwen Image 2.1 usadas nos testes I2V
- `_warmup/` — Os 4 vídeos de cold start (warmup)
