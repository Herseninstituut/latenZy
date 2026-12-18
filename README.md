# *latenZy*

Welcome to the *latenZy* repository—a Python and MATLAB toolbox containing two non-parametric, binning-free methods for estimating the onset of neural spiking activity with high temporal precision: `latenzy` and `latenzy2`. 

These methods leverage the cumulative distribution of spike times to detect time-locked changes in neural firing without relying on predefined time bins. Through an iterative process, they identify statistically significant changes in firing relative to a constant firing rate over the analysis window—whether aligned to a single event or contrasting experimental conditions. This framework provides data-driven estimates of when neural activity begins to change, without assuming any specific response pattern.

**If you use *latenZy* in your work, please cite the paper:** Haak R., Heimel J. A. (2025). *LatenZy: nonparametric, binning-free estimation of latencies from neural spiking data.* *Journal of Neurophysiology*. [https://doi.org/10.1152/jn.00332.2025](https://doi.org/10.1152/jn.00332.2025)

*LatenZy* is an extension of the ZETA-test for neural responsiveness, available for both [Python](https://github.com/Herseninstituut/zetapy) and [MATLAB](https://github.com/Herseninstituut/zetatest).

**New in v1.2 (December 2026):** at each step, `latenzy` and `latenzy2` now test the statistic of the ZETA test, the largest mean-subtracted deviation over the window (Python and MATLAB). Latencies are placed as before, at the largest deviation, but more weak responses are detected while false positives stay near α. Results can differ from earlier versions; see [Changes](#changes).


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
*Detecting neural spiking onset using `latenzy` (Python example, v1.2, window −0.1 to 1 s). Red × = estimate. The last panel shows the step that gave the estimate: the real deviation (blue) against the jittered data (grey), both mean-subtracted. The yellow circle marks the point the test uses (the largest mean-subtracted deviation), which need not be the estimate; here they coincide.*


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
*Detecting the onset of spiking divergence using `latenzy2` (Python example, v1.2, window −0.1 to 1 s). Red × = estimate. The last panel shows the step that gave the estimate: the real difference (blue) against trial-shuffled data (grey), both mean-subtracted. The yellow circle marks the point the test uses (the largest mean-subtracted deviation); here it lies later than the estimate. The example moves a quarter of the spikes between 100 and 200 ms after the event from one condition to the other, so the difference starts at 100 ms (estimate: 97.1 ms).*

## Changes
**v1.1.0 (October 2026): fix to the null statistic; results change.** Before v1.1.0, the null distribution used signed rather than absolute mean-subtracted peak deviations (Eq. 17 of the paper specifies the absolute value). As a result, the default Gumbel-based test was conservative, and the direct-quantile option (`use_direct_quant`/`useDirectQuant`) was liberal. With the fix, both run close to the nominal α. Re-running analyses made with earlier versions will detect more responsive units, mainly weakly responsive ones, and may give earlier latency estimates.

**v1.1.1 (November 2026): fix to data stitching for pre-event windows.** Before v1.1.1, when the analysis window started before the event (`use_dur[0] < 0` / `useDur(1) < 0`), the window start was compared to the previous event, so windows were treated as overlapping whenever `use_dur[1] + 2·|use_dur[0]| > ISI`, and the edges of neighbouring windows were counted twice. This inflated false positives (up to ~100% for constant-rate neurons). 

**v1.2.0 (December 2026): ZETA statistic for the significance test; results change.** At each iteration, `latenzy` and `latenzy2` (Python and MATLAB) now test the maximum over the window of |d(t) − mean d|, the statistic of the ZETA test, for the observed and the resampled data alike. Before v1.2.0, the statistic was the mean-subtracted deviation at the extremum of d only. The window is still narrowed to end at the extremum, so latencies are located as before; only the decision to accept a step changes, which makes the result depend less on where the window starts and ends. On hybrid data (real spontaneous activity of 1,156 superior colliculus units with responses of known onset added), false positives stay near α, and more responses are detected, mainly weak and sustained ones, without loss of accuracy. For `latenzy` this comparison is in the latenZy-LR preprint. For `latenzy2`, a +10 Hz step with the window starting at the event was detected in 86% instead of 74% of condition pairs, with 61% instead of 52% of latencies within 5 ms of the true onset. Re-running analyses made with earlier versions may detect more responsive units and give slightly different latencies. Also fixed: in Python, `latenzy2` could crash when a narrowed window left a trial-swapped condition without spikes.

## Python installation
To install this package globally in editable mode so you can use it anywhere, run:

```shell
cd python
pip install -e.
```

## Preparing your data
`latenzy` requires continuous spike and event times in absolute timestamps. If your data is trial-aligned (spikes relative to stimulus onset) and lacks original event times, you must reconstruct absolute spike times and provide the corresponding event timestamps. `latenzy2` accepts trial-aligned data directly. See the [preprocessing guidelines](./data_preparation.md) for detailed instructions.

We recommend including a short pre-event period (e.g., [-0.1 1]), so that the window contains spontaneous activity. Without one, estimates can be late, and a response that ends inside the window can be reported at its offset.

## Dependencies
- Python: NumPy, SciPy, Matplotlib
- MATLAB: Statistics and Machine Learning Toolbox; optionally Parallel Computing Toolbox (for `useParPool`)
