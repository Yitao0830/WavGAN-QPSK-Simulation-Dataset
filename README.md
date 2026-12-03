# Wav-GAN QPSK Simulation Dataset

Simulation data for research on QPSK waveform restoration with Wav-GAN. The archive contains 500,000 samples and five NumPy arrays.

## Download

- [Download WavGAN_QPSK_Simulation_Dataset.zip (276 MB)](https://github.com/Yitao0830/WavGAN-QPSK-Simulation-Dataset/releases/download/v1.0.0/WavGAN_QPSK_Simulation_Dataset.zip)
- [Version 1.0.0 release](https://github.com/Yitao0830/WavGAN-QPSK-Simulation-Dataset/releases/tag/v1.0.0)

## Files

Extract the ZIP file into a local directory. All arrays are stored in NumPy `.npy` format with `float32` values.

| File | Shape | Description |
| --- | --- | --- |
| `clean_waveforms.npy` | `(500000, 2, 48)` | Clean reference waveforms |
| `impaired_waveforms.npy` | `(500000, 2, 48)` | Impaired waveforms |
| `labels.npy` | `(500000,)` | QPSK symbol labels |
| `true_h.npy` | `(500000, 2)` | True channel coefficients |
| `estimated_h.npy` | `(500000, 2)` | Estimated channel coefficients |

## Loading the data

```python
from pathlib import Path
import numpy as np

# Directory containing the five extracted .npy files
data_dir = Path("WavGAN_QPSK_Simulation_Dataset")

clean = np.load(data_dir / "clean_waveforms.npy", mmap_mode="r", allow_pickle=False)
impaired = np.load(data_dir / "impaired_waveforms.npy", mmap_mode="r", allow_pickle=False)
labels = np.load(data_dir / "labels.npy", mmap_mode="r", allow_pickle=False)
true_h = np.load(data_dir / "true_h.npy", mmap_mode="r", allow_pickle=False)
estimated_h = np.load(data_dir / "estimated_h.npy", mmap_mode="r", allow_pickle=False)

print(clean.shape, impaired.shape, labels.shape)
```

## File integrity

- Archive: `WavGAN_QPSK_Simulation_Dataset.zip`
- Size: `276074869` bytes
- SHA-256: `d94e803d2706b6f67d850b8273c10ee50149247d478e871cb3b1a1f998dffede`

The ZIP archive has been checked for integrity.
