# Mantis

> **A lightweight, modular monitor for orchestrating profiling tools and unifying their output.**

Mantis keeps your experiments simple: define what to run in YAML, let Mantis coordinate benchmarks and collectors, and get clean, analysis‑ready results in a **Uniform Data Schema (UDS)** (CSV/JSON/Parquet/Pandas).

---

## Quick Links

- **Install** → [Installation Instructions](https://github.com/mseryn/mantis-monitor/wiki/Installation-Instructions)
- **Run** → [Running Mantis](https://github.com/mseryn/mantis-monitor/wiki/Running-Mantis)
- **Configure** → [The Config File](https://github.com/mseryn/mantis-monitor/wiki/Config-File-and-Module)
- **Architecture & APIs** → [Modules Overview](https://github.com/mseryn/mantis-monitor/wiki/Mantis-Architecture)
- **UDS** → [Uniform Data Schema](https://github.com/mseryn/mantis-monitor/wiki/Unified-Data-Schema) *(placeholder)*
- **Examples** → `tests/` in the repo

---

## Why Mantis?

- **Lightweight & userspace** — no elevated privileges; easy to deploy on shared clusters.  
- **Unified Data Schema (UDS)** — consistent results across tools and platforms.  
- **Extensible** — add new **Benchmarks**, **Collectors**, or **Formatters** by subclassing base classes.  
- **Config‑driven** — reproducible experiments defined in YAML.  
- **Plays nice with others** — complements existing frameworks by focusing on orchestration and data unification.

---

## How It Works (at a glance)

<img width="413" height="880" alt="mantis-flow (1)" src="https://github.com/user-attachments/assets/9edb33e3-edbe-4c90-b90c-a5b1e4128bcc" />




---

## 5‑Minute Quick Start

1) **Install** (in a fresh venv)
```bash
python3 -m venv mantis-venv
source mantis-venv/bin/activate
git clone https://github.com/mseryn/mantis-monitor.git
cd mantis-monitor
pip install .
```

2) **Smoke test** (Echo)
```bash
mantis-monitor tests/test_1_echo.yaml
# -> generates test_1_echo.csv
```

3) **Peek at results**  
Open the CSV; you’ll see a single-row result in the **UDS** format, e.g.
```
0,0,EchoTest,TTCCollector,0,,seconds,baseline_duration,solo,0.00097
```
See the [UDS docs](https://github.com/mseryn/mantis-monitor/wiki/Unified-Data-Schema) for field meanings.

---

## Minimal Config Example

```yaml
# tests/test_1_echo.yaml
benchmarks:
  - type: generic_benchmark
    name: EchoTest
    cmd: echo "Hi I'm echoing"; sleep 1

collection_modes:
  ttc:
    - ""

formatter_modes:
  - CSV

iterations: 1
log: true
time_count: 1000
test_name: test_1_echo
```

Run with:
```bash
mantis-monitor tests/test_1_echo.yaml
```

---

## Modules (Architecture)

- **Configuration** — parses/validates YAML and exposes structured settings.  
- **Monitor** — orchestrates runs (setup → execute → collect → format).  
- **Benchmark** — your workload (scripts/programs or custom classes).  
- **Collector** — adapters for profiling/telemetry tools (e.g., `perf`, `nvidia-smi`, `/proc`, IPMI).  
- **Formatter** — writes results (CSV/JSON/Parquet/Pandas).  

Read the full docs: [Modules Overview](https://github.com/mseryn/mantis-monitor/wiki/Mantis-Architecture).

---

## Built‑in Tests

- **Echo** — sanity check, near‑instant run → `tests/test_1_echo.yaml`  
- **Sleep** — simple timing example → `tests/test_2_sleep.yaml`  

How to run: see [Running Mantis](./mantis_run.md).

---

## Roadmap (short list)

- Additional collectors (eBPF/BPFTool, vendor profilers).  
- Live export to dashboards (e.g., Grafana).  
- More flexible facility integrations (e.g., HPCM).  
- Community‑friendly plugin surface for third‑party modules.

---

## Contributing

Issues and PRs are welcome. If you’re adding a new module type, please include:  
- a minimal example config,  
- sample output in UDS, and  
- brief docs for your class (Constructor args, expected environment/tools, failure modes).

---

## Citation

If you use Mantis in academic work, please cite the project. We are only on a university site right now at [this link](http://www.cs.iit.edu/~lan/publications/mantis-aug-2022.pdf).

---

## License

GNU LESSER GENERAL PUBLIC LICENSE. See `LICENSE` in the repository.