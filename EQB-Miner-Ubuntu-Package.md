A new unofficial .deb Ubuntu package has been created.

It has only been tested with AMD and CPU mining. Please tell us how it works for you, especially if you try it with NVIDIA cards.

## Docker
The easiest way to try it is to use Docker:

```
docker run --rm -it --network host darvs/eqbminer-ppa:v01.00 eqbminer -u equibit -p equibit --generate-to "eqbtestnet1qrappns9a3rvhz6xtegh9nywcazmq3kt08z0ec6" --coinbase-sig "AwesomeSauce" -D -o http://localhost:18331 --no-default-config -S auto --algo keccak
```

This would start a CPU-Only miner that would connect to the node at http://localhost:18331 , but you can replace everything after the eqbminer line with standard bfgminer arguments.

## Outside of Docker

The PPA repository is available [here](https://launchpad.net/~darvs/+archive/ubuntu/eqbminer)

The easiest way to install it (at your own risks) is:
```
sudo add-apt-repository ppa:darvs/eqbminer
sudo apt update
sudo apt install eqbminer
```

The EQB Miner executable is named `eqbminer`