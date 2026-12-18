# *latenZy*

Welcome to the *latenZy* repository—a Python and MATLAB toolbox containing two non-parametric, binning-free methods for estimating the onset of neural spiking activity with high temporal precision: `latenzy` and `latenzy2`. 

These methods leverage the cumulative distribution of spike times to detect time-locked changes in neural firing without relying on predefined time bins. Through an iterative process, they identify statistically significant changes in firing relative to a constant firing rate over the analysis window—whether aligned to a single event or contrasting experimental conditions. This framework provides data-driven estimates of when neural activity begins to change, without assuming any specific response pattern.

**If you use *latenZy* in your work, please cite the paper:** Haak R., Heimel J. A. (2025). *LatenZy: nonparametric, binning-free estimation of latencies from neural spiking data.* *Journal of Neurophysiology*. [https://doi.org/10.1152/jn.00332.2025](https://doi.org/10.1152/jn.00332.2025)

*LatenZy* is an extension of the ZETA-test for neural responsiveness, available for both [Python](https://github.com/Herseninstituut/zetapy) and [MATLAB](https://github.com/Herseninstituut/zetatest).

**New in v1.2 (December 2026):** each step is now tested with the statistic of the ZETA test, which makes detection more sensitive to weak responses without more false positives. Latencies are located as before. See [Changes](#changes).


## Estimating response latencies using *latenZy*
`latenzy` is designed to estimate **when neural responses begin following discrete events** (e.g., stimulus onset) by detecting event-locked changes in spiking rates. 


**Python example:**
```python
from latenzy import latenzy

t, s_latenzy = latenzy(spike_times, event_times, use_dur)
print(f"Estimated latency: {t:.2f} ms")
```

**MATLAB example:**
```matlab
[t, sLatenzy] = latenzy(spikeTimes, eventTimes, useDur);
fprintf('Estimated latency: %.2f ms\n', t);
```

`use_dur`/`useDur` is a window around the event times (e.g., [-0.1 1] or 1 when only including post-event time)

![Estimation example](example_figs/latenzy_ex_v3.png)
*Detecting neural spiking onset using `latenzy` (Python example). Red × = estimate; yellow circle = point used by the test (here the same).*


## Estimating when spiking starts to diverge between conditions using *latenZy2*
`latenzy2` identifies the time point at which neural spiking **begins to diverge between experimental conditions** (e.g., hit vs miss or attended vs unattended).
  
**Python example:**
```python
from latenzy import latenzy2

t, s_latenzy2 = latenzy2(spike_times1, event_times1, spike_times2, event_times2, use_dur)
print(f"Estimated latency: {t:.2f} ms")
```

**MATLAB example:**
```matlab
[t, sLatenzy2] = latenzy2(spikeTimes1, eventTimes1, spikeTimes2, eventTimes2, useDur);
fprintf('Estimated latency: %.2f ms\n', t);
```

`use_dur`/`useDur` is a window around the event times (e.g., [-0.1 1] or 1 when only including post-event time)

![Estimation example](example_figs/latenzy2_ex_v3.png)
*Detecting the onset of spiking divergence using `latenzy2` (Python example). Red × = estimate; yellow circle = point used by the test.*

## Changes
**v1.1.0 (October 2026): fix to the null statistic; results change.** Before v1.1.0, the null distribution used signed rather than absolute mean-subtracted peak deviations (Eq. 17 of the paper specifies the absolute value). As a result, the default Gumbel-based test was conservative, and the direct-quantile option (`use_direct_quant`/`useDirectQuant`) was liberal. With the fix, both run close to the nominal α. Re-running analyses made with earlier versions will detect more responsive units, mainly weakly responsive ones, and may give earlier latency estimates.

**v1.1.1 (November 2026): fix to data stitching for pre-event windows.** Before v1.1.1, when the analysis window started before the event (`use_dur[0] < 0` / `useDur(1) < 0`), the window start was compared to the previous event, so windows were treated as overlapping whenever `use_dur[1] + 2·|use_dur[0]| > ISI`, and the edges of neighbouring windows were counted twice. This inflated false positives (up to ~100% for constant-rate neurons). 

**v1.2.0 (December 2026): ZETA statistic for the significance test; results change.** In `latenzy` and `latenzy2` (Python and MATLAB), each step is now tested with the largest mean-subtracted deviation over the window, the statistic of the ZETA test, instead of the deviation at the peak only. The window is still narrowed to the peak, so latencies are located as before; only the decision to accept a step changes. In tests on simulated and real spike trains, false positives stayed at the nominal α and more weak responses were detected. Re-running earlier analyses may detect more responsive units and give slightly different latencies. The plots now also mark the point the test uses (yellow circle). Also fixed: in Python, `latenzy2` could crash when a narrowed window left a resampled condition without spikes.

## Python installation
To install this package globally in editable mode so you can use it anywhere, run:

```shell
cd python
pip install -e.
```

## Preparing your data
`latenzy` requires continuous spike and event times in absolute timestamps. If your data is trial-aligned (spikes relative to stimulus onset) and lacks original event times, you must reconstruct absolute spike times and provide the corresponding event timestamps. `latenzy2` accepts trial-aligned data directly. See the [data preparation guidelines](./data_preparation.md) for detailed instructions.

We recommend including a short pre-event period (e.g., [-0.1 1]), so that the window contains spontaneous activity. Without one, estimates can be late, and a response that ends inside the window can be reported at its offset.

## Dependencies
- Python: NumPy, SciPy, Matplotlib
- MATLAB: Statistics and Machine Learning Toolbox; optionally Parallel Computing Toolbox (for `useParPool`)
