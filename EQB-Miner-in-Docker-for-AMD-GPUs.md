It's possible to run EQB Miner for AMD GPUs on Ubuntu inside Docker.

## Requirements
* You need to have the AMD amdgpu-pro drivers already installed.
* You also need to install the OpenCL ICD:<br>
`sudo apt install opencl-amdgpu-pro-icd`

* You also need docker. I use the docker.io version:<br>
`sudo apt install docker.io`

## Launch
Once you got all that you can run:<br>
`docker run -it --network host  --env EQB_ADDRESS="eqbtestnet1qrappns9a3rvhz6xtegh9nywcazmq3kt08z0ec6" --env NODE_ADDRESS="http://localhost:18331" --device=/dev/dri -v /opt/amdgpu-pro:/opt/amdgpu-pro -v /etc/OpenCL:/etc/OpenCL -w /bfg/ darvs/eqb-bfg-amd:v01.00 sh -c "./bfg"`