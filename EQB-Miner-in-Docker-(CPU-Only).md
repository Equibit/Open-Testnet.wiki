It's possible to run EQB Miner for CPU mining on Ubuntu inside Docker.

## Requirements
* You need to have docker installed. I use the docker.io version:<br>
`sudo apt install docker.io`

## Launch
You can launch the miner with:<br>
`docker run --rm -it --network host --env EQB_ADDRESS="eqbtestnet1qrappns9a3rvhz6xtegh9nywcazmq3kt08z0ec6" --env NODE_ADDRESS="http://localhost:18331" -w /bfg/ darvs/eqb-bfg-cpu:v01.00 sh -c "./bfg"`