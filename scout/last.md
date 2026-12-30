# Scout

Added (review each, then merge; to measure one, name it in `[gpu]`: the bench measures what you serve):

- `nvidia-nemotron-labs-dory2.0-4b` from `nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF` (official; hosts: modal, kaggle)
- `muse-glimmer-1.5-30b-gsq-rco` from `ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF` (community; hosts: modal, kaggle)
- `muse-glimmer-1.5-30b-uncensored` from `AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF` (community, uncensored; hosts: modal, kaggle)
- `qwen4-35b-a3b-uncensored` from `AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF` (community, uncensored; hosts: kaggle)
- `muse-glimmer-1.5-30b` from `unsloth/Muse-Glimmer-1.5-30B-GGUF` (official; hosts: modal, kaggle)

Skipped:

- `neuphonic/neutts-mini-1`: not a text model (text-to-speech)
- `ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF`: no GGUF quant fits a host's GPU
