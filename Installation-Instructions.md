# Installation Instructions

Mantis is distributed as a Python package.  

It is recommended to install Mantis inside a virtual environment to avoid interfering with system packages.

## Prerequisites
- **Linux** (tested on Ubuntu, Fedora, and similar distributions).  
- **Python 3.12** (other >=3.7 versions may work, but 3.12 is the most recently tested).  
- `git` for cloning the repository.  

If Python3 is not installed, please follow the instructions for your distribution (e.g., `apt`, `dnf`, or `yum`).

---

## Steps to Install

1. **Create a virtual environment**  

```bash
python3 -m venv mantis-venv
```

2. **Activate the virtual environment**  

```bash
source mantis-venv/bin/activate
```

3. **Clone the repository and navigate to it**  

```bash
git clone https://github.com/mseryn/mantis-monitor.git
cd mantis-monitor
```

4. **Install Mantis into the virtual environment**  

```bash
pip install -m .
```

---

✅ At this point, `mantis-monitor` should be available in your environment.  
You can verify the installation by running:  

```bash
mantis-monitor --help
```