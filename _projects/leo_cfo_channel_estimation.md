---
layout: page
title: CFO and Channel Estimation for Dual-Polarized Hybrid LEO Multiuser MIMO–OFDM Uplinks
description: Frequency offset and channel estimation for a 5G NR satellite uplink, evaluated with 3GPP NTN channel models, NR numerology, and satellite band n256.
img: assets/img/projects/leo/card_leo_uplink.png
importance: 3
---

**Manuscript:** N. Reyhanian, P. Ramezani, A. Kalantari, and E. Björnson, "CFO and Channel Estimation for Dual-Polarized Hybrid LEO Multiuser MIMO–OFDM Uplinks," journal manuscript. _The estimation method will be shared after publication. This page describes the problem, the scenario studied, and the simulation results._

**Standards basis:** 3GPP NTN for 5G NR · TR 38.811 channel models · TR 38.821 noise and propagation assumptions · satellite band n256 · DM-RS and SRS pilots

<div class="row justify-content-sm-center">
    <div class="col-md-8 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/leo/card_leo_uplink.png" title="Dual-polarized LEO multiuser uplink" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

<div class="row text-center mt-4 mb-1">
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">550&nbsp;km</div>
      <div style="font-size: 0.85rem;">orbit altitude, at 53° inclination</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">800 ports</div>
      <div style="font-size: 0.85rem;">20×20 dual-polarized satellite array, served by 200 RF chains per polarization</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">10 stations</div>
      <div style="font-size: 0.85rem;">two aircraft and eight ground terminals sharing a 10&nbsp;MHz uplink at 2&nbsp;GHz</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">3 pilot symbols</div>
      <div style="font-size: 0.85rem;">one DM-RS and two SRS symbols per 14-symbol slot</div>
    </div>
  </div>
</div>
<p style="font-size: 0.8rem; text-align: center; opacity: 0.8;">Default scenario in the manuscript, based on 3GPP TR 38.811 and TR 38.821.</p>

### 3GPP NTN simulation setup

The simulation scenario is built on 3GPP's work on non-terrestrial networks (NTN) for 5G New Radio (NR). The table lists what each part of the simulation takes from 3GPP.

| Simulation element | 3GPP basis |
| :--- | :--- |
| Channel profiles | NTN-TDL-D by default, also NTN-TDL-A100 and NTN-TDL-C5 (TR 38.811, Sec. 6.9.2) |
| Delay spread | Elevation-dependent values (TR 38.811, Table 6.7.2-3a) |
| Shadowing | Urban line of sight, 4&nbsp;dB standard deviation (TR 38.811, Table 6.6.2-2) |
| Receiver noise density | −199.7&nbsp;dBW/Hz (TR 38.821) |
| Atmospheric absorption | Below 0.1&nbsp;dB at the simulated elevations, so neglected (TR 38.821) |
| Carrier | 2&nbsp;GHz uplink in NR satellite band n256 |
| Numerology | 10&nbsp;MHz channel, 30&nbsp;kHz subcarrier spacing, 24 resource blocks |
| Pilots | One DM-RS and two SRS symbols in a 14-symbol slot |

### The problem

Before a low-Earth-orbit (LEO) satellite can decode a multiuser MIMO–OFDM uplink, its receiver has to learn two things for every earth station: the carrier frequency offset (CFO) and the channel. Earth stations, which include user terminals and gateways, share the same pilot time and frequency resources, so all of them have to be separated from one received pilot block.

Earth stations remove most of the Doppler shift before transmitting, using satellite positioning and the predicted orbit. What remains is a residual offset caused by position and orbit errors, the station's own motion, and oscillator mismatch between the station and the satellite. It differs from station to station. In OFDM it rotates the phase from one symbol to the next and leaks energy between subcarriers, which ties the offset to the channel in the received pilots. The two are therefore estimated jointly.

The channel itself is hard to observe. Hybrid analog–digital arrays use fewer RF chains than antennas, so the receiver gets fewer pilot observations. Dual polarization means estimating four co- and cross-polarized components for each path. The satellite knows the direction each station's signal arrives from, but scattering near the station creates departure directions that the satellite cannot resolve, and path delays rarely fall on the sampling grid.

Long links also push the station's power amplifier close to saturation, where it distorts the pilots. The manuscript includes this nonlinearity in the pilot model, together with hybrid processing, dual polarization, intercarrier interference, and colored noise after combining.

### Scenario studied

- Satellite: 550&nbsp;km orbit at 53° inclination, with a 20×20 dual-polarized planar array, 200 RF chains per polarization, and 31&nbsp;dB array gain.
- Earth stations: 10 by default, spread over a region of 100&nbsp;km radius. Two are aircraft at 10&nbsp;km altitude flying at 1000&nbsp;km/h, and the rest are ground terminals moving at up to 120&nbsp;km/h. Each has a 2×2 dual-polarized array with two RF chains and two streams per polarization, and 6&nbsp;dB array gain.
- Transmit power: 0 to 20&nbsp;dBW per station at the power-amplifier input, with a Rapp amplifier model that saturates at 10&nbsp;dBW in the results shown here.
- Waveform: 2&nbsp;GHz carrier (NR band n256), 10&nbsp;MHz channel, 30&nbsp;kHz subcarrier spacing, 512 subcarriers of which 288 are active, and a 36-sample cyclic prefix.
- Channel: the 3GPP NTN-TDL-D profile for ground terminals and a single line-of-sight ray for aircraft, with 4&nbsp;dB lognormal shadowing for ground terminals.
- Frequency offsets: the modeled error sources give at most 16.5% of the subcarrier spacing. The comparisons across transmit power and the BER results draw offsets of up to 19% to stress the estimators.

### Simulation results

<div class="row text-center mt-3 mb-1">
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">≥&nbsp;4.6&nbsp;dB</div>
      <div style="font-size: 0.85rem;">lower channel NMSE than every benchmark, at every power tested</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">0.3–1.0&nbsp;dB</div>
      <div style="font-size: 0.85rem;">from the Cramér–Rao lower bound on channel NMSE</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">−40.8&nbsp;dB</div>
      <div style="font-size: 0.85rem;">channel NMSE at 20&nbsp;dBW</div>
    </div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div class="card p-3 h-100">
      <div style="font-size: 1.7rem; font-weight: 700; color: var(--global-theme-color);">≈6.5&nbsp;Hz</div>
      <div style="font-size: 0.85rem;">CFO RMSE at 20&nbsp;dBW (2.18×10<sup>−4</sup> of the 30&nbsp;kHz subcarrier spacing)</div>
    </div>
  </div>
</div>
<p style="font-size: 0.8rem; text-align: center; opacity: 0.8;">3GPP NTN-TDL-D channel for ground terminals, line of sight for aircraft. 10 earth stations, three pilot symbols, 30 channel realizations.</p>

<div class="row">
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/channel_nmse_vs_power.png" title="Channel NMSE versus transmit power" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Channel error against eight benchmarks and the Cramér–Rao lower bound (CRLB). The proposed estimator goes from −24.2&nbsp;dB at 0&nbsp;dBW to −40.8&nbsp;dB at 20&nbsp;dBW. The closest benchmarks, ME-PDFS-EM/ARD and SAGE-ECM/ARD, are at least 4.6&nbsp;dB higher.
        </div>
    </div>
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/cfo_rmse_vs_power.png" title="Normalized CFO RMSE versus transmit power" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            CFO error, normalized to the subcarrier spacing. Four benchmarks come within 5% of the proposed estimator, so its advantage is in the channel estimate. These five are 1.03 to 1.05 times the CRLB at 20&nbsp;dBW. The other four benchmarks have larger errors.
        </div>
    </div>
</div>

<div class="row">
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/channel_profiles.png" title="Channel NMSE for different fading laws and channel profiles" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Channel error at 15&nbsp;dBW with ground terminals only. Changing the first tap from Rayleigh to strongly Ricean (top) moves the proposed estimator by about 0.2&nbsp;dB. Across the 3GPP NTN-TDL-A100, C5, and D profiles (bottom), it is 4.0 to 8.7&nbsp;dB below the two benchmarks.
        </div>
    </div>
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/cfo_range.png" title="Channel NMSE and CFO RMSE versus CFO range" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Channel error (top) and CFO error (bottom) as the offset range grows to 19% of the subcarrier spacing, at 0&nbsp;dBW (left) and 15&nbsp;dBW (right). Channel error changes by at most about 0.2&nbsp;dB. CFO accuracy is similar for all three methods.
        </div>
    </div>
</div>

<div class="row">
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/users_and_pilots.png" title="Channel NMSE and CFO RMSE versus user count and pilot count" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Going from 5 to 20 stations (left) raises the channel error by 1&nbsp;dB, from −38.7 to −37.7&nbsp;dB. Going from three to five pilot symbols (right) lowers it from −38.3 to −41.2&nbsp;dB. The large advantage over the benchmarks needs at least three pilot symbols. With two, part of the transmit space is never observed.
        </div>
    </div>
    <div class="col-md-6 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/coded_ber.png" title="Coded BER with estimated and true channel state information" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Coded BER with a rate-1/6 LDPC code. No errors were observed at 10&nbsp;dBW, and points without errors are drawn below the axis. At 15 and 20&nbsp;dBW, BER rises again because the nonlinear amplifier distorts the data. Results there are within 3% of those with true channel knowledge, and no errors were observed with ideal data amplifiers.
        </div>
    </div>
</div>

### Runtime

A CUDA implementation of the estimator takes **15.7&nbsp;ms** per channel on average and 12.5&nbsp;ms in median on one NVIDIA RTX A6000. It was timed on 2,500 new channel realizations, 500 at each transmit power, with 10 earth stations and three pilot symbols. Each channel was estimated on its own, without a starting point from an earlier channel.

<div class="row justify-content-sm-center">
    <div class="col-md-8 mt-3">
        {% include figure.liquid path="assets/img/projects/leo/runtime_cdf_by_power.png" title="CDF of the GPU run time per channel" class="img-fluid rounded z-depth-1" zoomable=true %}
        <div class="caption">
            Cumulative distribution of the run time per channel, on a logarithmic time axis. Each channel counts once, with the median of three timed runs. Over all powers, 83% of channels finish within 20&nbsp;ms, 95% within 32.2&nbsp;ms, and 99% within 59.7&nbsp;ms. The slowest took 587&nbsp;ms. The mean grows from 9.3&nbsp;ms at 0&nbsp;dBW to 23.1&nbsp;ms at 20&nbsp;dBW.
        </div>
    </div>
</div>

The times include pilot preprocessing and CPU–GPU transfers. They leave out the one-time receiver and CUDA setup, signal generation, and performance evaluation.

### Simulation testbed

The simulator and estimators are written in Python with NumPy and SciPy. CuPy provides optional GPU acceleration, multiprocessing and concurrent.futures run realizations in parallel, threadpoolctl controls BLAS threading, and Matplotlib draws the plots.
