# Integrated-GPU Long-Context Benchmark Validity — Notes

Privacy-safe supporting evidence for
[integrated-gpu-long-context-benchmark-validity.md](integrated-gpu-long-context-benchmark-validity.md).

## Measurement method

- Use one server process for each profile. Stop other model servers first.
- Build a prompt from a repeated document with a needle in the middle and an instruction
  at the end. Target about 70K tokens. Measure the exact token count with the server
  tokenizer.
- Send one request with cold prefill. Generate 1,024 tokens with greedy sampling and
  `ignore_eos`.
- Record the server timings: prompt tokens, prompt milliseconds, predicted tokens,
  predicted milliseconds, and draft acceptance.
- **Fit margin:** the heap cap minus the sum of the model, KV, rotation, RS, and
  compute buffers at load.
- **Live margin:** the adapter total minus the GPU adapter shared use, sampled after
  the request.

## Contaminated runs

| Run | Symptom | Cause | Clean re-run |
| --- | --- | --- | --- |
| 1 | prefill about 11.8 t/s, wall about 6,164 s | started on battery; the GPU clock dropped | 47.4 t/s prefill, 6.59 t/s decode, 1,636 s |
| 6 | decode 0.24 t/s, wall 5,810 s | 2,600 s timestamp gap at generated token 625; automatic maintenance | 5.93 t/s decode, 1,727 s |

Both re-runs had a wall time equal to prompt time plus decode time within 1 s.

## Ranking reversal

- A 128-token `llama-bench` run made a small micro-batch look about 20 times faster. At
  70K depth, the same setting was slower.
- A 32K frontier ranked profiles differently from the 70K matrix. The 70K run moved the
  fastest profile to a smaller context with more GPU layers.

## Margins

- Fit margin across the valid profiles ranged from about 1.3 to 4.0 GiB.
- The live peak was usually about 200 MiB lower than the fit margin.
- One profile had fit 1,483 MiB and live 1,244 MiB. Another had fit 1,376 MiB and live
  1,445 MiB. The live number can be higher when the adapter total exceeds the heap
  figure.
- The tight profile had fit 455 MiB and live 364 MiB. Both values are below the 1 GiB
  floor.

## Speculation at depth

- At 262K, speculation gave 6.98 t/s decode against 7.08 t/s without it, and 44.0 t/s
  prefill against 56.4 t/s.
- Draft acceptance was 0.37 to 0.46.

## Depth-bound decode

- A fully GPU-resident dense model had 32.6 t/s prefill but 1.74 t/s decode at 70K
  depth. The large q8 KV cache dominates each decoded token.
- This is a real limit, not a stall. The log had no timestamp gap.
