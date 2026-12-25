# How many uplinks must be observed together? Service feasibility in wireless federated learning

**Koffka Khan · Computational supplement S1**

[Download the computational supplement (ZIP, 1.17 MB)](https://raw.githubusercontent.com/koffka-lab/uplink-service-feasibility/main/Uplink_Causal_Computations.zip)

The archive contains 154 files with the source code, derived data, exact certificates, simulation results, CPU training records and three vector figures. Its README maps each research question to the relevant programs and outputs, including the priority comparisons, Pareto frontier and upper-tail concentration in Section 11.3.

## Verify and unpack the archive

Check the archive against this SHA-256 digest before extracting it.

```text
36f89a399268954c389be113b824f6ebfde105766eff4d8d2129eda8e494faaf
```

```sh
sha256sum Uplink_Causal_Computations.zip
unzip Uplink_Causal_Computations.zip -d uplink
cd uplink
```

## Check the results

Use a fresh Python 3.12 virtual environment and keep assertions enabled. From the extracted directory, install the dependencies and run the manuscript checks.

```sh
python -m pip install -r requirements.txt
python -B manuscript_checks.py
```

The included README lists all 22 offline checks. For a full CPU run, use a writable copy and run `python -B run_all.py --timings` on Linux with a C++17 compiler. This regenerates the derived outputs and measures local execution times.

## Source data

The scripts retrieve and verify six [NUWiNS 5G uplink files](https://github.com/NUWiNS/sigcomm-5gmemu-5g-mmWave-uplink-data/tree/255526a8b067347377016e825090c02ff0fa1315/throughput/static/5g) at the recorded revision. The training workload uses the [digits dataset](https://doi.org/10.24432/C50P49) distributed with scikit-learn. The source recordings and images remain with their providers. The archive includes data provenance and instructions for using local copies.
