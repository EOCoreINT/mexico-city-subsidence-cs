# Mexico City subsidence: joint Sentinel-1 + NISAR wrapped-phase inversion

> **Private research repository.** It contains unpublished PhysInSAR results. Do not make it public, or share the
> figures and numbers, until the co-authors have agreed.

Mexico City is built on drained lake clays and sinks at some of the fastest rates measured anywhere: more than
30 cm/yr in ALOS L-band time series (Chaussard et al., 2014) and up to about 40–50 cm/yr in recent Sentinel-1 studies
(Cigna & Tapete, 2021; Chaussard et al., 2021), fastest in the former lakebed in the east. This repository is the
first real-data test of **PhysInSAR**: one fit of the wrapped phase of two radar wavelengths at once, Sentinel-1
(C-band) and NISAR (L-band), compared with the standard route of unwrapping each interferogram with SNAPHU and
fitting a rate per pixel (SBAS).

![PhysInSAR joint fit against SNAPHU + SBAS](figures/06_velocity_joint_vs_sbas.png)
*Up and east velocity from the PhysInSAR joint fit (left), from SNAPHU + SBAS with east/up fusion (middle), their
difference, and a profile from the stable reference to the fastest subsidence in the northeast.*

## Key results

| | PhysInSAR joint (mean ± std over seeds) | SNAPHU + SBAS |
|---|---|---|
| Up velocity, check area in the old lakebed | **−218 ± 10 mm/yr** | – |
| Up velocity, northeast | **−241 ± 19 mm/yr** | – |
| LOS velocity at the check area, Sentinel-1 / NISAR | −155 / −170 mm/yr | −134 / −197 mm/yr |
| RMS difference between the two methods, up / east | 38 / 32 mm/yr | |

**Against GNSS.** Two stations in the area have velocities (Nevada Geodetic Laboratory, MIDAS, long-term averages):

| Station | GNSS up | PhysInSAR joint up | SNAPHU + SBAS up | GNSS LOS, C / L | PhysInSAR LOS, C / L | SNAPHU + SBAS LOS, C / L |
|---|---|---|---|---|---|---|
| MMX1 (fast) | −264.9 | −265.6 | −280.2 | −189 / −207 | −192 / −207 | −188 / −226 |
| ICMX (slow) | −25.7 | −27.7 | −11.6 | −21 / −18 | −22 / −20 | +5 / −20 |

Both stations agree closely with the joint fit, but two stations are too few for an RMS, and MIDAS velocities are
multi-year averages rather than rates over June–October 2026. Treat this as a consistency check, not a validation.

**Hold-out test** (7 of 36 Sentinel-1 interferograms left out and predicted; mean coherence of the held-out phase
with the prediction, higher is better):

| Method | Coherent cells | Strong motion (> 50 mm/yr) | Check area | Northeast |
|---|---|---|---|---|
| SNAPHU + SBAS (HyP3) | 0.428 | 0.457 | **0.473** | 0.568 |
| PhysInSAR, Sentinel-1 alone | 0.439 | **0.467** | 0.461 | 0.581 |
| PhysInSAR joint | **0.440** | **0.467** | 0.414 | **0.619** |

## What the notebook does

1. **Data access with pygeofetch.** NISAR GUNW products from ASF and Sentinel-1 SLCs from the Copernicus Data Space,
   over the same area and months.
2. **Sentinel-1 interferograms without filtering**, because PhysInSAR's likelihood needs the raw phase noise.
3. **Checks before any fit.** Coherence (product against phase scatter), sign convention on the known subsidence,
   azimuth fringes, triplet closure, phase that follows terrain, and the phase at a check area read directly from
   the wrapped phase, without unwrapping.
4. **An independent Sentinel-1 processor.** The same pairs formed with ASF HyP3 (ISCE2), compared pair by pair with
   pygeofetch.
5. **Joint fit** (NISAR first, then Sentinel-1 added) and the **SNAPHU + SBAS** comparison on the same grids.
6. **Validation:** GNSS, hold-out, seed spread, and GeoTIFF export of east/up velocities for both methods.

## Data

| | NISAR (L-band) | Sentinel-1 (C-band) |
|---|---|---|
| Geometry | Ascending, track 19, frame 11 | Ascending, relative orbit 78, Sentinel-1C and 1D |
| Period | 15 June – 13 October 2026 (provisional products) | 17 June – 21 October 2026 |
| Stack | 10 dates, 9 nearest-time pairs (12 days, one 24-day pair) | 22 dates at a 6-day revisit; 36 interferograms used in the fit (HyP3) |
| Grid | 150 m | 120 m |

Area: eastern Mexico City (Iztapalapa), `BBOX = (-99.183, 19.278, -99.003, 19.438)`. Reference: the Pedregal lava
field, stable volcanic rock in the southwest (−99.160, 19.310, radius 800 m). Check area in the old lakebed:
(−99.090, 19.415).

## What I learned

* **Check the interferograms with a second processor.** pygeofetch's Sentinel-1 interferograms failed the closure
  and check-area tests here; the same pairs from HyP3 (ISCE2) passed. Pair by pair, the two agreed with a median
  of only 0.60 (some pairs below 0.1), so the joint fit uses HyP3's Sentinel-1. Finding the cause in pygeofetch is
  open; its orbit geometry matches ESA's geolocation grid to about 0.003 ms in azimuth, so the orbits are not it.
* **A chain of pairs has no closure loops.** NISAR's nine pairs form a single chain, so nothing in the data separates
  a per-date atmosphere or ionosphere screen from motion; with loose screens the NISAR-only fit even produced
  uplift in the northeast. Tight ionosphere priors and a warm start fixed it, and more NISAR pairs will fix it properly.
* **The joint fit predicts held-out data best where motion is fastest, not everywhere.** At the check area SNAPHU
  + SBAS predicts better, which is the next thing to understand.

![The phase at the check area, read without unwrapping](figures/04_check_area_pygeofetch_hyp3_nisar.png)
*The line-of-sight rate that best explains the wrapped phase at the check area, from pygeofetch's and HyP3's
Sentinel-1 interferograms and from NISAR. NISAR and HyP3 agree on subsidence; pygeofetch's interferograms do not.*

## More figures

| | |
|---|---|
| ![First look](figures/01_first_look.png) | ![LOS rate without unwrapping](figures/02_los_rate_without_unwrapping.png) |
| One interferogram, mean coherence and backscatter per sensor | LOS rate from the shortest pairs, read without unwrapping |
| ![Sentinel-1 closure](figures/03_sentinel1_closure.png) | ![pygeofetch minus HyP3](figures/05_pygeofetch_minus_hyp3.png) |
| Triplet closure of the pygeofetch Sentinel-1 interferograms | Phase difference, pygeofetch minus HyP3, for six pairs |

## Run it

**Requirements.** Python 3.12 or newer, [pygeofetch](https://github.com/EOCoreINT/pygeofetch) ≥ 2.7.2 with the ASF
NISAR patch described in the notebook, PhysInSAR (private; install from your clone), SNAPHU on the PATH, and the
HyP3 SDK for section 6c. Accounts: Copernicus Data Space (Sentinel-1) and NASA Earthdata (NISAR, HyP3).

```bash
conda env create -f environment.yml          # edit the PhysInSAR path in it first
conda activate mexico-city-subsidence
cp config.example.yaml config.yaml           # optional: your own data folder and switches
jupyter lab mexico_city.ipynb
```

* **Credentials** are stored once per machine by pygeofetch (encrypted, or in the system keyring). They are never
  written into the notebook or the config.
* **config.yaml** overrides the settings marked `cfg(...)` in section 0 (data folder, optional steps). It is in
  `.gitignore`.
* **Disk:** each Sentinel-1 SLC is 4–8 GB before cropping and each NISAR GUNW file about 2.3 GB; budget
  150–250 GB. Everything is cached under `DATA_DIR`, and re-running skips work already done.

## Repository layout

```
mexico_city.ipynb       the notebook, with the outputs of the last full run
config.example.yaml     local settings to copy to config.yaml
environment.yml         conda environment
requirements.txt        pip requirements
figures/                figures from the notebook, used in this README
```

## Next steps

* GNSS velocities over the InSAR period itself (Nevada Geodetic Laboratory daily series), for more stations.
* A descending geometry (NISAR track 113, Sentinel-1 tracks 41 and 143) to constrain north motion.
* A full year of NISAR to separate seasonal motion from the trend.
* Find and fix the pygeofetch Sentinel-1 problem, so the fit no longer depends on HyP3.

## Related

* [pygeofetch](https://github.com/EOCoreINT/pygeofetch): data access and the Sentinel-1 InSAR chain.
* [Earlier Mexico City case study](https://github.com/EOCoreINT/mexico-subsidence-project): pygeofetch end to end
  with 67 Sentinel-1 scenes and SBAS.

## References

* Chaussard, E., Wdowinski, S., Cabral-Cano, E., Amelung, F. (2014). Land subsidence in central Mexico detected by
  ALOS InSAR time-series. *Remote Sensing of Environment*, 140, 94–106.
* Chaussard, E., Havazli, E., Fattahi, H., Cabral-Cano, E., Solano-Rojas, D. (2021). Over a century of sinking in
  Mexico City: no hope for significant elevation and storage capacity recovery. *JGR Solid Earth*, 126.
* Cigna, F., Tapete, D. (2021). Present-day land subsidence rates, surface faulting hazard and risk in Mexico City
  with 2014–2020 Sentinel-1 IW InSAR. *Remote Sensing of Environment*, 253, 112161.

## Licence

No licence yet: all rights reserved until the repository is made public.

Samuel Appiah Kubi · Copernicus Master in Digital Earth, Paris Lodron University Salzburg
