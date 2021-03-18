[Firesim](https://fires.im/) is a platform for running FPGA-accelerated, cycle-accurate simulations on AWS. The simulations run orders of magnitude faster than a software-based, cycle-accurate simulator such as Verilator.

This page describes one of our Firesim topologies as well as how to reproduce our results.

# Firesim Topology

The figure below shows the topology used for most of our Firesim evaluations.
It is a simple topology that only requires one `f1.2xlarge` instance, which has a single VU9P FPGA.
The simulated nanoPU runs inside the Firesim infrastructure on the FPGA.
The Firesim infrastructure enables us to tune parameters such as simulated network link latency and it ensures that the simulation is cycle-accurate.

The FPGA simulation is connected to a cycle-accurate, [C++ load generator](https://github.com/l-nic/firesim/blob/lnic-dev/target-design/switch/switch.cc) running on the host CPU via a simulated network link over PCIe.
The load generator generates requests for the nanoPU and measures the end-to-end response time (in terms of simulated clock cycles).
Firesim allows us to simulate processing of tens of thousands of requests in just a few minutes.

[[images/Firesim-topo.png]]

The general simulation flow is as follows:
1. `cd ~/chipyard/sims/firesim/deploy`
2. `EXP_CONFIG=workloads/lnic-evaluation/config_<experiment-name>_runtime.ini`
3. `firesim -c $EXP_CONFIG launchrunfarm`
4. `firesim -c $EXP_CONFIG infrasetup`
5. `firesim -c $EXP_CONFIG runworkload`
6. Wait for the simulation to complete.
7. `firesim -c $EXP_CONFIG terminaterunfarm`

While waiting for the simulation to complete, you can ssh into the F1 instance from your manager instance and attach to either the simulated nanoPU's console or the load generator's log file:
```
ssh F1_INSTANCE_IP
screen -r fsim0   # attach to the simulated nanoPU's console
screen -r switch0 # attach to the load generator's log file
```

We have created a simple script that runs all the firesim simulations sequentially so that the above commands do not need to be entered manually:
```
./run_firesim_sims.sh
```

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

Next, compile the RISC-V test programs if you have not already done so:
```
$ cd ~/chipyard/tests-lnic
$ make
$ cd ~/chipyard/tests-icenic
$ make
```

## Run

**TODO**

## Analyze the Results

We will use a [Jupyter notebook](https://jupyter.org/) to view the simulation results.
Jupyter notebooks, plus `matplotlib`, plus `pandas` is a great way of interacting with and visualizing data.
Run the following command to start the jupyter notebook server if it is not already running. This command will run in the foreground so we recommend running it in a separate tab:
```
$ cd ~
$ jupyter notebook
```

Visit: http://localhost:8888 in your browser and log onto the jupyter notebook server.
Note that we are able to do this because we are forwarding port 8888 over the ssh connection to the manager.

Open the `Firesim-Evals.ipynb` notebook located in the `chipyard/sims/firesim/deploy/` directory.
Select the option to restart and run all cells.
At this point, you should be able to view all the plots created from the Firesim simulation results and it should closely match the plots presented in the paper.

# Build the FPGA image

Compiling an FPGA image from the Chisel source code takes several hours.
In order to expedite this process, we have provided a pre-compiled FPGA image that runs the simulated nanoPU in Firesim.
However, you may also want to modify the Chisel source code and generate your own FPGA image.
Here are the instructions to do so.

**TODO**

# Additional Topologies

In addition to the one described at the top of this page, we have also used other Firesim topologies in our evaluations.
One of those topologies uses 81 AWS FPGAs to simulate 81 nanoPU servers.
Getting access to this many AWS FPGA requires special permission from AWS so it is a non-trivial simulation to run.
We plan to describe other nanoPU Firesim evaluations here in the future.