# Mantis Configuration

Mantis experiments are defined using **YAML configuration files**.  
A config file specifies which benchmarks to run, which performance metrics to collect, how to format outputs, and metadata for the test.  

This page introduces the configuration layout, with progressively more complex examples.

---

## Configuration Layout

Each configuration file typically includes the following sections:

- **`benchmarks`** — list of tests or commands to run  
- **`collection_modes`** — performance metrics and profiling modes  
- **`formatter_modes`** — output formats (CSV, Pickle, etc.)  
- **`iterations`** — number of benchmark repetitions  
- **`log`** — enable/disable logging (`true` / `false`)  
- **`time_count`** — timeout or execution window (milliseconds)  
- **`test_name`** — unique identifier for the experiment

---

## Example 1 — Minimal Benchmark

```yaml
benchmarks:
  - type: generic_benchmark 
    name: EchoTest
    cmd: echo "Hi I'm echoing; sleep 1"

collection_modes:
  ttc:
    - ''

formatter_modes:
  - CSV

iterations: 1
log: true
time_count: 1000
test_name: test_echo
```

**Highlights:**

- Runs a simple command via the `generic_benchmark` type.  
- Collects *time-to-completion* (`ttc`) only.  
- Produces results as CSV.  
- Serves as the simplest possible test.

---

## Example 2 — Custom Module Benchmark

```yaml
benchmarks:
  - type: TestBench
    name: SleepTest
    waittimes:
      - 2
      - 4

collection_modes:
  ttc:
    - ''
  utilization:
    - memory_info

formatter_modes:
  - CSV

iterations: 1
log: true
time_count: 1000
test_name: test_2_sleep
```

**Highlights:**

- Uses a custom module (`TestBench`) rather than a shell command.  
- Runs `sleep` with durations of 2s and 4s.  
- Collects both *time-to-completion* and *memory utilization*.  
- Still outputs CSV.  

> ⚠️ **Note:** Most users will not write custom modules.  
> The `generic_benchmark` type is sufficient for command-driven experiments.

---

## Example 3 — Complex Multi-Mode Benchmark

```yaml
benchmarks:
  - type: generic_benchmark
    name: ExampleCommandLineTest
    cmd: ./run/this/command

  - type: generic_benchmark
    name: SlightlyMoreComplex
    cmd: ./run/this/command
    setup: ./run/setup/command
    teardown: ./run/teardown/command
    venv: /loc
    env: specify-env-variables

collection_modes:
  ttc:
    - ''
  utilization:
    - memory_info
  perf:
    - instructions
    - major-faults
  nvidia:
    modes:
      - utilization_time
      - memory_basic_time
      - gpu_trace
  gen:
    - sm_80

formatter_modes:
  - PandasPickle
  - CSV

iterations: 1
log: true
time_count: 1000  # milliseconds
test_name: test_application
```

**Highlights:**

- Runs two command-line benchmarks.  
  - The second includes **setup**, **teardown**, and environment configuration.  
- Enables multiple data collectors:  
  - CPU counters (`perf`)  
  - GPU utilization & tracing (`nvidia`)  
  - Memory profiling (`utilization`)  
- Outputs in **CSV** and **Pandas Pickle** for flexible downstream analysis.  

This structure reflects a *realistic* experiment with multiple tools integrated.

---

## Key Takeaways

- **`generic_benchmark`** is the most common entrypoint — run commands or scripts directly.  
- **Custom modules** are supported but optional.  
- **Setup/teardown hooks** simplify environment management between runs.  
- **Multiple collection modes** can run simultaneously for richer performance data.  
- **Flexible formatters** allow CSV for portability, Pickle for Python workflows, and more.