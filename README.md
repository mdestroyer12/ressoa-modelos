# Modelos de IA do Ressoa

Modelo usado pelo app Ressoa (opção **Máximo** em Configurações → Modelo da IA) para escrever a
letra das músicas no próprio celular, com o [whisper.cpp](https://github.com/ggml-org/whisper.cpp).

| Arquivo | O que é | Tamanho | SHA-256 |
|---|---|---|---|
| `ressoa-turbo-ft-q5_0.bin` (release `v1`) | Whisper large-v3-turbo ajustado para rap/trap/anirap em português, formato ggml quantizado em 5 bits (q5_0) | 574.041.212 bytes | `2ac493525552e97d5d2e1c3d9077c0ce20d302b3d5619e0170e165d259da23d7` |

Baseado no [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) da
OpenAI (licença MIT). O app baixa o arquivo sozinho e confere o SHA-256 antes de usar.
