# WeChat video-call uplink traces and MMCPP models

Three de-identified packet traces from WeChat video calls, with fitted Markov-modulated compound Poisson process (MMCPP) arrival models and the code used to fit them.

## Traces

The CSV files in `data/` contain the steady-call portion of each recording. Each row represents one packet. The two integer columns are `arrival_time_ticks_100ns` (ticks relative to that recording's first packet, with one tick equal to 0.1 µs) and `packet_size_bytes` (packet length in bytes). Packet order is preserved, including arrivals at the same tick.

| Recording | CSV file | Packets | Alignment offset |
| --- | --- | ---: | ---: |
| 1 | `Wechat_videocall_1.csv` | 227,547 | 0 ms |
| 2 | `Wechat_videocall_2.csv` | 189,466 | 37 ms |
| 3 | `Wechat_videocall_3.csv` | 361,021 | 113 ms |

## Fitting and model parameters

The fitter subtracts each recording's alignment offset before pooling arrivals for a pair. It uses aggregate 1 ms packet counts on [0, 120) s for training and the empirical packet-length distribution from the same interval for the packet marks. It fits the one-state Poisson model in closed form and uses scaled Baum–Welch with three initializations for each candidate with 2–5 states. The state count is selected by the log-likelihood on [120, 180) s.

| Recording pair | Selected states | Model in `models/` |
| --- | ---: | --- |
| 1+2 | 4 | `fit_1+2.json` |
| 1+3 | 5 | `fit_1+3.json` |
| 2+3 | 4 | `fit_2+3.json` |

In each JSON file, `selected_M_best_val` identifies the selected model under `models`. Its `P_A` is the Markov transition matrix between 1 ms blocks, `pi_A` is the stationary state distribution, and `mu_per_block` is the mean packet count in each state per 1 ms block. Conditional on the block state, the packet count is Poisson with that mean. `empirical_packet_size_train` stores the common packet-length probability mass function, with length values in `unique_bytes` and their probabilities in `probs`.

## Run the fitter

Use Python 3.10 or later and run these commands from the package directory.

```bash
python -m pip install -r requirements.txt
python scripts/fit_mmcpp_from_trace.py --backend numpy --fit-workers 3
```

The NumPy backend runs without a C compiler and reports progress for each pair and candidate state count. It writes the new JSON files to `runs/refit/fitted_models/` and the candidate-order summary to `runs/refit/direct_fit_summary.csv`. `SHA256SUMS` lists the checksums of the supplied traces and model files.

## Citation and licenses

The citation metadata is in `CITATION.cff`. The traces and fitted parameter files are licensed under [CC BY 4.0](LICENSE-DATA). The scripts are licensed under the [MIT License](LICENSE).
