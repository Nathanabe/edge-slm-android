# Running a small language model on Android

Notes and results from running a 4-bit quantized Llama 3.2 1B model
on an Android phone using llama.cpp in Termux, with CPU only.

## Setup

- Device: Samsung SM-A366B, 5.2 GiB RAM
- Runtime: llama.cpp (Termux package), 4 threads, CPU backend
- Model: Llama 3.2 1B Instruct, Q4_K_M (763 MiB, 1.24B parameters)

## Results (llama-bench, 4 threads)

| Test | Tokens/sec |
| --- | ---: |
| Prompt processing (128 tokens) | 23.25 ± 2.48 |
| Generation (64 tokens) | 13.02 ± 1.50 |

An interactive llama-cli run of a short prompt measured 6.9 tokens/sec
for generation, so real-world speed varies with phone load and
temperature.

## Limits I hit

- Memory: the phone had about 2.1 GiB free with the model loaded, so
  larger models would leave little headroom.
- Quality: on the prompt "Explain in two sentences why offline AI
  matters for healthcare in Nigeria", the answer was fluent but vague
  and partly inaccurate.
- CPU only: no GPU backend was used in these tests.

## Reproduce

1. `pkg install llama-cpp wget`
2. Download the Q4_K_M GGUF of Llama-3.2-1B-Instruct
3. `llama-bench -m <model>.gguf -t 4 -p 128 -n 64`
