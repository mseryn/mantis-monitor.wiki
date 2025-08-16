# Mantis Modules Overview

Mantis is built around a small set of core modules, each with a well-defined role in the monitoring pipeline. Together, these modules form a consistent workflow: configuration defines the experiment, benchmarks provide the workload, collectors capture measurements, and formatters produce outputs for analysis.  

This modular design makes Mantis lightweight, extensible, and easy to adapt to new tools or workloads.

---

## Workflow

1. **Configuration**  
   - The user provides a YAML file describing the experiment: which benchmarks to run, which collectors to enable, and which output formats to produce.  
   - The `Configuration` module parses and validates this file, ensuring the setup is well-formed and the necessary tools are available.  

2. **Benchmark**  
   - Benchmarks represent the code or workload to be executed.  
   - The `Benchmark` module orchestrates setup, execution, and teardown, providing a uniform interface whether the workload is a simple script, a parameterized job, or a custom class.  

3. **Collector**  
   - Collectors wrap around system monitoring and profiling tools.  
   - The `Collector` module runs alongside benchmarks, extracting metrics (e.g., performance counters, utilization statistics, power data) and translating them into Mantis’s unified schema.  

4. **Formatter**  
   - Finally, collected results are passed to one or more formatters.  
   - The `Formatter` module converts unified data into user-ready outputs such as CSV, JSON, Parquet, or Pandas DataFrames, enabling easy downstream analysis.  

---

## Extensibility

- **Adding new benchmarks**: Subclass the `Benchmark` base class to integrate new workloads.  
- **Adding new collectors**: Extend the `Collector` base class to support additional monitoring/profiling tools.  
- **Adding new formatters**: Subclass the `Formatter` base class to produce outputs in new file formats.  
- **Configuration remains unchanged**: Once new modules are implemented, they can be selected and customized entirely through the YAML configuration, keeping the workflow user-friendly.  

---

This modular architecture makes Mantis both simple for end-users (via YAML) and powerful for developers (via extensible interfaces).  

---

# Formatter Module

The **Formatter** module defines the interface and implementations for converting collected monitoring data into user-ready output formats.  
It bridges Mantis’s unified data schema with downstream analysis tools by producing structured files in formats such as CSV, JSON, Pandas, or Parquet.

## Key Responsibilities
- Provide the `Formatter` base class for all output modules.  
- Convert Mantis’s unified schema into the requested output format(s).  
- Support multiple simultaneous output targets as configured in YAML.  
- Allow easy extension by subclassing `Formatter` to support new/custom formats.  
- Ensure consistency across outputs to simplify post-processing and analysis.  

## Design Notes
- All formatters accept unified data as input and return complete, user-ready artifacts.  
- Subclassing is the recommended way to add new output backends.  
- Formatter selection is driven by the `formatter_modes` entry in the configuration file.  

## Typical Usage
At the end of each experiment run, the monitor invokes one or more configured formatters.  
The result may be a CSV file for spreadsheet analysis, a JSON record for interoperability, or even serialized DataFrames for direct integration with scientific workflows.  

Refer to the module documentation for details on available formatters and instructions for creating custom subclasses.

---

# Benchmark Module

The **Benchmark** module defines the interface and mechanisms for representing user workloads to be monitored.  
A benchmark corresponds to the code, script, or workload the user wishes to execute under Mantis, with configurable setup and teardown steps.

## Key Responsibilities
- Provide the `Benchmark` base class for all user code integrations.  
- Support declarative configuration from YAML, including command, environment, setup, and teardown.  
- Manage the lifecycle of workloads: initialization, execution, and cleanup.  
- Allow extension for custom workloads or advanced benchmarking scenarios.  

## Design Notes
- Subclass `Benchmark` to create specialized benchmark types or integrate external tools.  
- Benchmarks may be executed standalone or as part of matrix/co-run experiments.  
- Execution orchestration is handled automatically by the monitor, guided by the configuration file.  

## Typical Usage
Benchmarks are instantiated from the YAML configuration and executed under monitoring.  
During execution, metrics are collected from the configured collectors and passed on to formatters for output.  

See the documentation for supported options, examples of YAML configuration, and guidance on writing new benchmark subclasses.

---

# Collector Module

The **Collector** module defines the interface for integrating monitoring and profiling tools with Mantis.  
Collectors manage the execution of tools (e.g., `perf`, `nvidia-smi`, `/proc`, IPMI), extract measurements, and convert raw results into Mantis’s unified schema.

## Key Responsibilities
- Provide the `Collector` base class for all monitoring/profiling integrations.  
- Handle discovery, configuration, execution, and data extraction for supported tools.  
- Translate heterogeneous tool outputs into Mantis’s consistent unified schema.  
- Enable extensibility through subclassing for new tools or custom data sources.  

## Design Notes
- All collectors must emit data in the unified schema to ensure compatibility with formatters.  
- Subclassing is the recommended approach for supporting additional tools or metrics.  
- Collectors are invoked automatically by the monitor loop, according to the user’s configuration.  

## Typical Usage
From the configuration file, Mantis instantiates one or more collectors for each experiment.  
Collectors run alongside benchmarks (in sequence or parallel, as appropriate), gather measurements, and provide results that are aggregated and passed to formatters for output.  

See the module documentation for supported collectors and instructions on extending Mantis with new integrations.

---

# Configuration Module

The **Configuration** module defines the `Configuration` class and related utilities for handling user-provided YAML configuration files.  
It acts as the central source of truth for experiment setup, describing benchmarks, collectors, and output formatters.

## Key Responsibilities
- Parse and validate YAML configuration files.  
- Expose configuration data in a structured programmatic form for use by benchmarks, collectors, and formatters.  
- Provide utilities for generating, modifying, and exporting default configurations.  
- Perform system checks for required tools (e.g., `perf`, `nvidia-smi`) to ensure readiness.  

## Design Notes
- YAML serves as the primary configuration format for ease of readability and extensibility.  
- Configuration errors (e.g., missing fields, invalid tool names) are surfaced early for user clarity.  
- Other modules (Benchmark, Collector, Formatter) consume configuration data directly, ensuring consistency across the monitoring workflow.  

## Typical Usage
Users specify experiment setup in a YAML file, including benchmarks to execute, collectors to run, and formatter outputs to produce.  
The Configuration module loads and validates this file, then provides structured access for the monitor to orchestrate the experiment.  

Refer to the documentation and example configs for details on supported options and expected YAML structure.


---

# Monitor Module

The **Monitor** module is the main orchestration layer that coordinates the execution of all Mantis components: benchmarks, collectors, and formatters.  
It serves as the entry point for running performance monitoring workflows as defined in the user’s configuration file.

## Key Responsibilities
- Parse command-line arguments, including the configuration file location.  
- Load and validate the user’s configuration using the `Configuration` class.  
- Instantiate and manage benchmark objects (user programs or scripts to be monitored).  
- Instantiate and manage collector objects (wrappers for monitoring/profiling tools).  
- Orchestrate the execution of all configured benchmarks and collectors, including support for co-running and matrix execution.  
- Aggregate measurement results in the unified schema.  
- Invoke formatters to write output data in user-specified formats.  

## Design Notes
- The monitor coordinates the full experiment lifecycle: setup, execution, teardown, collection, and output.  
- Uses asynchronous execution (`asyncio`) to efficiently handle concurrent collectors and benchmarks.  
- Supports both simple sequential experiments and complex co-running/matrix designs.  
- Output is handled at the end of each experiment iteration, using the formatter(s) specified in the configuration.  

## Typical Usage
The monitor is run via the `mantis-monitor` command-line tool:

```bash
$ mantis-monitor config.yaml
```

This will:  
1. Parse the YAML config file.  
2. Set up benchmarks and collectors.  
3. Run experiments as configured, collecting and aggregating measurements.  
4. Write results using the requested formatters.  

See the [config docs](https://github.com/mseryn/mantis-monitor/wiki/Config-File-and-Module) for details on supported configuration options.