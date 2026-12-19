# Running a small language model on Android

Notes and results from running 4-bit and 8-bit quantized versions of
Llama 3.2 1B on an Android phone using llama.cpp in Termux, with CPU only.

## Setup

- Device: Samsung SM-A366B, 5.2 GiB RAM
- Runtime: llama.cpp (Termux package), 4 threads, CPU backend
- Model: Llama 3.2 1B Instruct (1.24B parameters)
- Variants: Q4_K_M (763 MiB) and Q8_0 (1.22 GiB)

## Results: Q4_K_M vs Q8_0 (llama-bench, 4 threads, back to back)

| Variant | Size | Prompt processing (t/s) | Generation (t/s) |
| --- | ---: | ---: | ---: |
| Q4_K_M | 763 MiB | 25.04 ± 0.61 | 16.99 ± 0.06 |
| Q8_0 | 1.22 GiB | 29.67 ± 3.98 | 11.09 ± 0.35 |

- Generation was about 1.5x faster with Q4_K_M, and the file is about
  1.6x smaller.
- Prompt processing was slightly faster with Q8_0, but that result had
  high variance.
- Output quality was not systematically compared between the two
  variants.

## Run-to-run variation

An earlier Q4_K_M benchmark on the same phone measured 23.25 ± 2.48
(prompt) and 13.02 ± 1.50 (generation) tokens/sec. An interactive
llama-cli run measured 6.9 tokens/sec for generation. Speed on a phone
varies with load, temperature and background apps, so these numbers
are indicative, not exact.

## Limits I hit

- Memory: the phone had about 2.1 GiB free with a model loaded, so
  larger models would leave little headroom.
- Quality: on the prompt "Explain in two sentences why offline AI
  matters for healthcare in Nigeria", the Q4_K_M answer was fluent but
  vague and partly inaccurate.
- CPU only: no GPU backend was used in these tests.

## Reproduce

1. `pkg install llama-cpp wget`
2. Download the Q4_K_M and Q8_0 GGUF files of Llama-3.2-1B-Instruct
3. `llama-bench -m <model>.gguf -t 4 -p 128 -n 64`
