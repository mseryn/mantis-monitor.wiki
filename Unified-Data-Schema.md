# Mantis Unified Data Schema (UDS)

This document describes the **Unified Data Schema (UDS)** used by the Mantis performance monitoring toolkit. The UDS is designed to organize and represent monitoring and profiling data collected across heterogeneous HPC systems, enabling both structured time series data and scalar metrics to be captured consistently.

---

## 🔧 Format Overview

- The schema is **columnar** in flat formats (CSV, XML) and **nested** in modern formats (JSON, Parquet, SQL).
- Each row represents a *single collector run* for a specific benchmark/test iteration.
- Some values are scalars; others are structured as time series.

---

## 🧩 Metadata Fields

| Field            | Type     | Description |
|------------------|----------|-------------|
| `index`          | int      | Unique index of the experiment row. May repeat across collectors for the same benchmark. |
| `benchmark_name` | string   | Name of the benchmark (e.g., `omp_cg`, `gpu_cg`). |
| `test_name`      | string   | Optional experiment/test case name. |
| `collector_name` | string   | Name of the data collector used (e.g., `Utilization`, `TTCCollector`). |
| `iteration`      | int      | Iteration number of this test case (used for repeated trials). |
| `timescale`      | float or null | Sampling interval in milliseconds (if time series collector). |
| `units`          | string   | Unit system used by collector (e.g., `"seconds"`, `"bytes"`). `"unknown"` if not specified. |
| `measurements`   | list     | List of populated measurement keys (e.g., `["rss", "cpu_percent", "bytes_sent"]`). |
| `benchmark_set`  | string   | Identifier for a group of related benchmarks (e.g., `"solo"` or `"group1"`). |
| `duration`       | float    | Duration of the test run under this collector, in seconds. Includes overhead. |

---

## 📊 Measurement Fields

These fields contain either:

- **Single-value measurements** (float, int, etc.), or
- **Time series data** stored as a list of `[timestamp, value]` pairs.

| Field Name       | Type        | Description |
|------------------|-------------|-------------|
| `rss`            | list or float | Resident Set Size |
| `vms`            | list or float | Virtual Memory Size |
| `shared`         | list or float | Shared memory usage |
| `text`           | list or float | Text (code) segment memory |
| `lib`            | list or float | Memory used by libraries |
| `data`           | list or float | Data + heap segment |
| `dirty`          | list or float | Dirty pages |
| `cpu_percent`    | list or float | CPU utilization percent |
| `read_count`     | list or float | Number of read system calls |
| `write_count`    | list or float | Number of write system calls |
| `read_bytes`     | list or float | Bytes read from disk |
| `write_bytes`    | list or float | Bytes written to disk |
| `read_chars`     | list or float | Characters read from file descriptors |
| `write_chars`    | list or float | Characters written to file descriptors |
| `bytes_sent`     | list or float | Network bytes sent |
| `bytes_recv`     | list or float | Network bytes received |
| `packets_sent`   | list or float | Network packets sent |
| `packets_recv`   | list or float | Network packets received |
| `errin`          | list or float | Incoming packet errors |
| `errout`         | list or float | Outgoing packet errors |
| `dropin`         | list or float | Dropped incoming packets |
| `dropout`        | list or float | Dropped outgoing packets |

> ⏱️ Time series entries follow the format:  
> `[timestamp_seconds: float, value: number]`

---

## 📝 Notes

- The UDS is **optimized for structured formats** (JSON, Parquet, SQL). Flat formats like CSV are supported but may result in verbose or nested serialization.
- **Missing values** are allowed and may be represented as `null`, empty lists, or NaN depending on format.
- The `measurements` list provides a discoverable map of which metric fields are populated for each row.

---

## 💡 Example: Time Series Record (JSON)

```json
{
  "index": 2,
  "benchmark_name": "omp_cg",
  "collector_name": "Utilization",
  "iteration": 0,
  "timescale": 1000,
  "units": "unknown",
  "measurements": ["rss", "vms", "cpu_percent"],
  "benchmark_set": "solo",
  "duration": 4.51,
  "rss": [[1.23, 547389440], [2.33, 547389440]],
  "vms": [[1.23, 3109134336], [2.33, 3109134336]],
  "cpu_percent": [[1.23, 0.0], [2.33, 0.0]]
}
```

---

## 🔄 Compatibility

Mantis UDS can be exported to:

- **CSV/XML**: Flattened, time series expanded or serialized inline.
- **JSON/Parquet/DataFrames**: Native nested format.
- **SQL**: Via relational separation of metadata and timeseries tables.

---

## 📬 Questions?

See [Documentation](https://github.com/mseryn/mantis-monitor/wiki) or file an issue for help extending or interpreting the schema.