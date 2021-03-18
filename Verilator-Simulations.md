[Verilator](https://www.veripool.org/wiki/verilator) is a cycle-accurate, software Verilog simulator.
Relative to Firesim, it runs much slower but it is significantly easier to debug because it is able to produce full waveforms.

This page describes the Verilator simulation framework and how to use it to reproduce our results.

# Verilator Simulation Framework

The figure below depicts the Verilator simulation framework that we set up.

[[images/Verilator-Sims.png]]

The simulated nanoPU runs in a Verilator process that is able to execute about 1K cycles every second.
A timestamp module inserts timestamps into packets as they arrive at and depart from the nanoPU; we use these timestamps to measure the nanoPU's wire-to-wire latency and throughput.
The Verilator process is attached to a Linux TAP interface which functions as a virtual network for our simulations.

We use a Python unit testing framework which we call [net-app-tester.py](https://github.com/l-nic/chipyard/blob/lnic-dev/software/net-app-tester/net-app-tester.py) to generate test messages and process the nanoPU's response messages by reading and writing to the Linux Tap interface. It uses [Python Scapy](https://scapy.net/) for performing network IO.
The Python test program will log statistics such as latency or throughput and write the results to a CSV file.

The general simulation flow is as follows:
1. Start the Python `net-app-tester`, which will wait for an initial "boot complete" message sent by the nanoPU after it has booted and it ready to start processing packets.
2. Start the Verilator simulation.
3. Wait for the Python test to complete.
4. Kill the Verilator simulation.

The simulation results logged by the Python test program will be written to the `results/` directory and the waveforms produced by the Verilator simulations will be a `.vcd` file in the current directory.
You can view the waveforms using [gtkwave](http://gtkwave.sourceforge.net/).

We have created a simple program called [run_verilator_sims.py](https://github.com/l-nic/chipyard/blob/lnic-dev/software/net-app-tester/run_verilator_sims.py) which uses the Python subprocess module to manage both the Python unit testing process and the Verilator process.
This script makes it easier for the user to run the simulations.

# Running the Simulations

## Setup

First `ssh` into your manager instance if you have not already done so:
```
ssh -i firesim.pem -L 8888:localhost:8888 centos@YOUR_INSTANCE_IP
```

Set up the environment:
```
$ cd ~/chipyard/sims/firesim
$ source sourceme-f1-manager.sh
```

Next, compile the RISC-V test programs:
```
$ cd ~/chipyard/tests-lnic
$ make
$ cd ~/chipyard/tests-icenic
$ make
```

Next, compile the nanoPU (i.e., L-NIC) and Traditional (i.e., IceNIC) Verilator simulation models.
Each model will take about 15 minutes to compile.
```
$ cd ~/chipyard/sims/verilator
$ make debug CONFIG=LNICSimNetworkQuadRocketConfig -j16
$ make debug CONFIG=IceNICSimNetworkRocketConfig TOP=TopIceNIC MODEL=TestHarnessIceNIC VLOG_MODEL=TestHarnessIceNIC -j16
```
These simulation models only need to be recompiled if changes are made to the Chisel source code.

## Run

Run all the simulations (about 10 minutes):
```
$ cd ~/chipyard/software/net-app-tester/
$ sudo bash
# ./run_verilator_sims.py --all
```
After it completes, the results are logged as CSV files in the `results/` directory.

Note that you can also run each simulation separately if you prefer:
```
# ./run_verilator_sims.py --fig3
# ./run_verilator_sims.py --fig4
# ./run_verilator_sims.py --fig5
# ./run_verilator_sims.py --fig6
```

## Analyze the Results

We will use a [Jupyter notebook](https://jupyter.org/) to view the simulation results.
Jupyter notebooks, plus `matplotlib`, plus `pandas` is a great way of interacting with and visualizing data.
Run the following command to start the jupyter notebook server. This command will run in the foreground so we recommend running it in a separate tab:
```
$ cd ~
$ jupyter notebook
```

Visit: http://localhost:8888 in your browser and log onto the jupyter notebook server.
Note that we are able to do this because we are forwarding port 8888 over the ssh connection to the manager.

Open the `Verilator-Evals.ipynb` notebook located in the `chipyard/software/net-app-tester/` directory.
Select the option to restart and run all cells.
At this point, you should be able to view all the plots created from the Verilator simulation results and it should closely match the plots presented in the paper.
