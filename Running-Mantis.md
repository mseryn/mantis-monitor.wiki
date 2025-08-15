# Running Mantis

## General Instructions

## Built-in Tests

Mantis ships with two built-in tests which should function on modern Linux.

To run these tests, first cd into the mantis-monitor directory, and ensure the mantis-venv virtual environment is active (see [the install instructions](url) for more details).

### Test 1: Echo

With the mantis-venv active, run

`mantis-monitor tests/test_1_echo.yaml`

This should result in a .csv file `test_1_echo.csv`. Opening this file will show something similar to the following:

`0,0,EchoTest,TTCCollector,0,,seconds,baseline_duration,solo,0.00097`

This shows a test called `EchoTest` running in 0.00097 seconds. The format of this result uses the uniform data schema (UDS), Mantis's uniform data schema. For more details on the UDS, please visit its [dedicated page](url).

### Test 2: Sleep

With the mantis-venv active, run

`mantis-monitor tests/test_2_sleep.yaml`

This should result in a .csv file `test_2_sleep.csv`. Opening this file will show something similar to the following:


This shows a test called `EchoTest` running in 0.00097 seconds. The format of this result uses the uniform data schema (UDS), Mantis's uniform data schema. For more details on the UDS, please visit its [dedicated page](url).

## The Config File: Basics

For more details, please see the page on [the configuration file](url).
