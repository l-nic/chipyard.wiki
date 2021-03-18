[Verilator](https://www.veripool.org/wiki/verilator) is a cycle-accurate, software Verilog simulator.
Relative to Firesim, it runs much slower but it is significantly easier to debug because it is able to produce full waveforms.

This page describes the Verilator simulation framework and how to use it to reproduce our results.

# Verilator Simulation Framework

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

## Analyze Results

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
