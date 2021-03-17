This page provides an overview of the nanoPU source code repositories.
One high-level comment is that the source code refers to the nanoPU as L-NIC or Lightning NIC, which was the initial name of the project.
We felt that calling the design a "NIC" was misleading because it is really a NIC-CPU co-design.
We changed the name to "nanoPU" in order to include the processor design.
The name "nanoPU" is supposed to be short for nanoservice processing unit, where nanoservices are essentially extremely fine-grained microservices that process network requests in <1us.

The following sections provide an overview of the main repositories used to build and evaluate the nanoPU prototype.

## Chipyard

[Chipyard](https://github.com/l-nic/chipyard/tree/lnic-dev) is the top-level repository which contains the other repositories listed below as git submodules.
Here are a few important directories in the chipyard repo:

```
chipyard/
|-- test-lnic/ # nanoPU application code
|-- tests-icenic/ # Traditional NIC (i.e., IceNIC) application code
|-- sims/
|    |-- verilator/ # Verilator simulation infrastructure
|    |-- firesim / # Firesim repo
|-- software/ # Additional nanoPU application code as well as other useful software
|    |-- net-app-tester/ # Python unit testing framework for Verilator simulations
|    |-- firemarshal/ # FireMarshal repo
|-- generators/ # Chisel source code, mostly git submodules
     |-- lnic/ # L-NIC repo
     |-- icenet/ # IceNet repo
     |-- rocket-chip/ # Rocket-chip repo
```

See the [Chipyard documentation](https://chipyard.readthedocs.io/en/latest/index.html) for detailed information about the platform and its usage.

## Rocket Chip

The [Rocket-Chip](https://github.com/l-nic/rocket-chip/tree/lnic-dev) repo contains all of the Chisel source code for the modified RISC-V Rocket core.
Here is an overview of the relevant files:
```
rocket-chip/src/main/scala/rocket/ # All of the Chisel code for the Rocket core
|-- RocketCore.scala # Modified rocket core pipeline
|-- CSR.scala # Modified CSR File which instantiates the nanoPU's local TX/RX network queues
|-- LNICQueues.scala # Implements the nanoPU's local TX/RX network queues and thread scheduler
|-- LNICUtils.scala # Helper utilities
```

See the Chipyard documentation for more information about [Rocket-Chip](https://chipyard.readthedocs.io/en/latest/Generators/Rocket-Chip.html) and the [Rocket core](https://chipyard.readthedocs.io/en/latest/Generators/Rocket.html).

## L-NIC

The [L-NIC](https://github.com/l-nic/lnic) repo contains the Chisel source code that implements the nanoPU's NIC.
A block diagram of the NIC architecture is shown below:

[[images/transport-arch.png]]

Here is an overview of the important files:
```
lnic/src/main/scala/
|-- Arbiter.scala
|-- Assemble.scala
|-- Configs.scala
|-- Egress.scala
|-- Ingress.scala
|-- LNIC.scala
|-- Packetize.scala
|-- PktGen.scala
|-- RXQueues.scala
|-- SimUtils.scala
|-- Timers.scala
|-- Utils.scala
```

## Firesim

[Firesim](https://github.com/l-nic/firesim/tree/lnic-dev)

## Fire Marshal

[FireMarshal](https://github.com/l-nic/FireMarshal/tree/lnic-dev)

