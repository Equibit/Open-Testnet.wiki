# Release Notes

## v01.04

[EQB Miner](https://github.com/Equibit/bfgminer-eqb) is a fork of [bfgminer](https://github.com/luke-jr/bfgminer) that has been customized to use Equibit's SHA-3 hash. It runs only in CPU and/or GPU mode (no ASIC yet).

# Installation

## Windows binaries

* Download and unpack [eqb-miner-0104.zip](https://www.dropbox.com/s/3n3fo2acathxnun/eqb-miner-0104.zip?dl=0) to your local drive
* Optionally customize `start-bfgminer.bat` 
  * Generate a miner address by running this command in the `eqb-node` folder:
  * `equibit-cli.exe -datadir=data getnewaddress EQBminer bech32`
  * You should get an address that looks like `eqbtestnet1qrappns9a3rvhz6xtegh9nywcazmq3kt08z0ec6`
  * Replace the address in `start-bfgminer.bat` with your own after the `--generate-to` option
  * If you changed the RPC name or password in `data\equibit.conf` you will have to update them here too

## Ubuntu

* Get the source: `git clone https://github.com/Equibit/bfgminer.git`
* Run `./autogen.sh` and resolve any missing dependencies
  * Typically `sudo apt install uthash-dev libjansson-dev libcurl4-openssl-dev libncursesw5-dev`
* Configure the build
  * If you want CPU-only mining, run: `sh reconfigure-cpu.sh`
  * If you want GPU-only mining, run: `sh reconfigure-gpu.sh`
  * If you want both, run: `sh reconfigure-combo.sh`
* Run `make`

## Ubuntu Package

There's an unofficial EQB Miner Ubuntu package available. Details [here](EQB-Miner-Ubuntu-Package)

## Ubuntu Resources
* AMD GPU drivers download: https://www.amd.com/en/support
* AMD GPU opencl howto: https://linuxconfig.org/install-opencl-for-the-amdgpu-open-source-drivers-on-debian-and-ubuntu

## Docker

[CPU-Only Miner inside Docker on Ubuntu](EQB-Miner-in-Docker-(CPU-Only))<br>
[AMD-GPU Miner inside Docker on Ubuntu](EQB-Miner-in-Docker-for-AMD-GPUs)<br>

# Command Line

* On windows customize and run `start-bfgminer.bat`
* More doc available in the repo's [README](https://github.com/Equibit/bfgminer)

* On linux create a shell script:
```
bfgminer -u [username] -p [password] --generate-to [miningaddress] --coinbase-sig "[Some text you want in the coinbase transaction]" -D -o http://localhost:18331 --no-default-config -S opencl:auto --algo keccak --set-device OCL0:intensity=d 2> debug.log
```

## Options

* `username` and `password` should correspond to `rpcuser` and `rpcpassword` in the `equibit.conf` file
* make sure `miningaddress` is a bech32 address
* use `-S auto` if CPU-mining
* use `--set-device` only if GPU-mining
