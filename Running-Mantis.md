# Running Mantis

## General Instructions

Mantis experiments are launched using the `mantis-monitor` command-line tool.  
All runs require an active virtual environment (see [the installation instructions](https://github.com/mseryn/mantis-monitor/wiki/Installation-Instructions) for details) and a valid YAML configuration file.  

---

## Built-in Tests

Mantis ships with two simple built-in tests designed to verify that your installation is working correctly. These tests should run on any modern Linux system.  

To run them:  
1. Activate the `mantis-venv` virtual environment.  
2. Change directory into the `mantis-monitor` repository.  

### Test 1: Echo

Run the following:  

```bash
mantis-monitor tests/test_1_echo.yaml
```

This will generate a CSV file named `test_1_echo.csv`. Opening the file should show a line similar to:

```
0,0,EchoTest,TTCCollector,0,,seconds,baseline_duration,solo,0.00097
```

This result shows a test called **EchoTest** completing in 0.00097 seconds.  
The output format follows Mantis’s **Uniform Data Schema (UDS)**. For more details, see the [UDS documentation](https://github.com/mseryn/mantis-monitor/wiki/Unified-Data-Schema).  

---

### Test 2: Sleep

Run the following:  

```bash
mantis-monitor tests/test_2_sleep.yaml
```

This will generate a CSV file named `test_2_sleep.csv`. Opening the file should show output similar to:

```
0,0,SleepTest,TTCCollector,0,,seconds,baseline_duration,solo,2.0001
```

This indicates a test called **SleepTest**, where the benchmark simply sleeps for 2 seconds.  
As with the Echo test, the results follow the **Uniform Data Schema (UDS)**. See the [UDS documentation](https://github.com/mseryn/mantis-monitor/wiki/Unified-Data-Schema) for details.  

---

## The Config File: Basics

Each run is defined by a YAML configuration file specifying benchmarks, collectors, and formatters.  
For more details on the available options and examples, see the documentation on [the configuration file](https://github.com/mseryn/mantis-monitor/wiki/Config-File-and-Module).  