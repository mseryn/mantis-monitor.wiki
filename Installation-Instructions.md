Mantis is offered as a Python package.

On Linux, make sure Python3 is installed. If it isn't, follow the instructions for your distribution. Mantis was most-recently tested on Python 3.12.

To install Mantis:

1. Create a virtual environment

`python3 -e venv mantis-venv`

2. Activate the virtual environment

`. mantis-venv/bin/activate`

3. Clone the mantis-monitor GitHub repository, and move to the top-most level directory:

`git clone https://github.com/mseryn/mantis-monitor.git`
`cd mantis-monitor`

4. Install Mantis in the virtual environment

`pip3 install .`