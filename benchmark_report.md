# Relatório de Benchmark — LTX-2.5 22B Distilled

- **Configuração**: `1280x704` · `5s` (`121` frames @ `24 fps`) · Two-Stage Distilled (8 + 3 steps, `euler_ancestral`)
- **Atualizado em**: `2026-11-24 19:30:31`

## Resumo por Modelo (Cold vs Hot)

| Modelo | Text Encoder | Warmup Cold (s) | Média Hot T2V (s) | Média Hot I2V (s) | Média Geral Hot (s) | Total 5 Vídeos Hot (s) | Speedup vs INT8 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **INT8** | INT8 | 106.0s | 76.4s | 86.4s | **80.4s** | 401.9s | 1.00x |
| **W4A8** | W4A8 | 72.8s | 62.1s | 73.3s | **66.6s** | 333.0s | 1.21x |
| **Q4** | W4A8 | 345.9s | 592.5s | 494.3s | **553.2s** | 2765.9s | 0.15x |
| **Q2** | W4A8 | 127.5s | 117.7s | 274.1s | **180.2s** | 901.2s | 0.45x |

## Tempos Detalhados por Prompt (Hot)

| Modelo | Warmup (Cold) | texto_1 | texto_2 | texto_3 | imagem_1 | imagem_2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **INT8** | 106.0s | 79.1s | 76.8s | 73.1s | 90.5s | 82.4s |
| **W4A8** | 72.8s | 61.7s | 64.2s | 60.4s | 74.4s | 72.3s |
| **Q4** | 345.9s | 617.0s | 390.6s | 769.8s | 599.4s | 389.2s |
| **Q2** | 127.5s | 122.0s | 112.7s | 118.5s | 116.6s | 431.5s |

## Todos os Arquivos Gerados

| Modelo | Teste | Tipo | Modo | Tempo (Wall) | Tempo (Server) | Tamanho | Arquivo |
| --- | --- | --- | --- | ---: | ---: | ---: | --- |
| INT8 | warmup_cold | cold_warmup | T2V | 106.0s | 105.5s | 5.71 MB | `INT8_warmup_cold_5s_105.5s.mp4` |
| INT8 | texto_1 | hot | T2V | 79.1s | 77.9s | 2.53 MB | `texto_1_5s_77.9s.mp4` |
| INT8 | texto_2 | hot | T2V | 76.8s | 76.3s | 4.66 MB | `texto_2_5s_76.4s.mp4` |
| INT8 | texto_3 | hot | T2V | 73.1s | 71.5s | 4.6 MB | `texto_3_5s_71.5s.mp4` |
| INT8 | imagem_1 | hot | I2V | 90.5s | 89.1s | 2.44 MB | `imagem_1_5s_89.1s.mp4` |
| INT8 | imagem_2 | hot | I2V | 82.4s | 81.6s | 4.77 MB | `imagem_2_5s_81.6s.mp4` |
| W4A8 | warmup_cold | cold_warmup | T2V | 72.8s | 71.8s | 5.68 MB | `W4A8_warmup_cold_5s_71.8s.mp4` |
| W4A8 | texto_1 | hot | T2V | 61.7s | 61.0s | 2.78 MB | `texto_1_5s_61.0s.mp4` |
| W4A8 | texto_2 | hot | T2V | 64.2s | 62.7s | 4.68 MB | `texto_2_5s_62.7s.mp4` |
| W4A8 | texto_3 | hot | T2V | 60.4s | 59.4s | 3.75 MB | `texto_3_5s_59.4s.mp4` |
| W4A8 | imagem_1 | hot | I2V | 74.4s | 72.5s | 2.41 MB | `imagem_1_5s_72.5s.mp4` |
| W4A8 | imagem_2 | hot | I2V | 72.3s | 71.3s | 4.3 MB | `imagem_2_5s_71.3s.mp4` |
| Q4 | warmup_cold | cold_warmup | T2V | 345.9s | 344.4s | 5.69 MB | `Q4_warmup_cold_5s_344.4s.mp4` |
| Q4 | texto_1 | hot | T2V | 617.0s | 614.3s | 2.59 MB | `texto_1_5s_614.3s.mp4` |
| Q4 | texto_2 | hot | T2V | 390.6s | 388.5s | 4.58 MB | `texto_2_5s_388.5s.mp4` |
| Q4 | texto_3 | hot | T2V | 769.8s | 768.0s | 4.23 MB | `texto_3_5s_768.0s.mp4` |
| Q4 | imagem_1 | hot | I2V | 599.4s | 594.1s | 2.42 MB | `imagem_1_5s_594.1s.mp4` |
| Q4 | imagem_2 | hot | I2V | 389.2s | 386.2s | 4.15 MB | `imagem_2_5s_386.2s.mp4` |
| Q2 | warmup_cold | cold_warmup | T2V | 127.5s | 125.8s | 8.74 MB | `Q2_warmup_cold_5s_125.8s.mp4` |
| Q2 | texto_1 | hot | T2V | 122.0s | 119.9s | 4.53 MB | `texto_1_5s_119.9s.mp4` |
| Q2 | texto_2 | hot | T2V | 112.7s | 112.2s | 7.11 MB | `texto_2_5s_112.2s.mp4` |
| Q2 | texto_3 | hot | T2V | 118.5s | 116.7s | 6.83 MB | `texto_3_5s_116.7s.mp4` |
| Q2 | imagem_1 | hot | I2V | 116.6s | 115.6s | 2.91 MB | `imagem_1_5s_115.6s.mp4` |
| Q2 | imagem_2 | hot | I2V | 431.5s | 430.7s | 9.75 MB | `imagem_2_5s_430.7s.mp4` |
