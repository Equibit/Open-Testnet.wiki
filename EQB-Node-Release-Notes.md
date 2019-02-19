## v02.15

With the completion of [issue #117](https://github.com/equibit/equibit-core/issues/117) which converts rpcauth to SHA-3 the core software is "feature-complete" for mainnet. Note that besides the Equibit rebranding the initial feature set includes
* SHA-3 hash
* logistic curve block subsidies
* Dark Gravity Wave difficulty adjustment
* all BIPs activated as of Bitcoin 0.16.3 enabled  

Notably the feature set will not include security issuance in the first mainnet release, we're aiming for an MVP first meaning mineable and tradeable tokens.

Except for rpcauth credentials, this release is backwards compatible and upgrading is optional. There is a new [python script](https://github.com/Equibit/equibit-core/blob/dev/share/rpcauth/eqb_rpcauth.py) to generate a SHA-3 compatible password for rpcauth.

## v02.08

This is a maintenance release, just automated tests and refactoring. Upgrading is optional.

### upgrading wallets from v01.* to v02.*

If you are upgrading from a v01.25 or previous wallet and want to keep any EQB received first export the wallet before upgrading:
```
equibit-cli -datadir=[path] dumpwallet mywallet
```
The command will output the path to the wallet file:
```
{
  "filename": "/home/david/Equibit/mywallet"
}
```
You can use any valid file name in place of `mywallet`.
Then upgrade the node, then import the wallet:
```
equibit-cli -datadir=[path] importwallet mywallet
```
This can take a long time depending on how big the wallet file is so be patient.
(Hundreds of thousands of transactions can take more than an hour to import.)

If you are running the node in a docker container you will want to dump the wallet to the `/data` folder:

Login to a bash shell first
```
docker exec -it [container id] bash
% ec dumpwallet /data/mywallet
```

Then after upgrading to v02 you can run `ec` directly from docker:
```
docker exec [container id] ec importwallet /data/mywallet
```

## v02.01

* Sets the wallet version to 0.2.1 to correspond with the node version.

This version is backwards compatible with the blockchain but **not** backwards compatible with existing wallets. If you are upgrading you should create a new data folder. You can transfer existing testnet EQB to the new wallet by running previous versions of the core to send EQB to the new wallet's address (totally optional).


## v01.25

* Fixes RPC `importwallet` bug [#261](https://github.com/Equibit/equibit-core/issues/261)
* Fixes RPC `importprivkey` returns `Invalid private key encoding` error message [#262](https://github.com/Equibit/equibit-core/issues/262)

This version is compatible with the previous two versions in terms of consensus rules.

## v01.18

In this version we are testing a new format for the bech32 address, e.g. `eqbtestnet1qelfpnf98d3c4y4ncxws5mr079emmd3kl3aaks7`. The way the address is generated has not changed (see CLI Commands below).

The consensus rules have not changed so the blockchain is compatible with v01.11. Upgrading is optional but nodes running different versions will not be able to exchange funds using bech32 addresses.

## v01.11

If upgrading from a previous version make sure you use a different data folder. The consensus rules have changed, specifically the coinbase maturity has been reset to 100 confirmations from 10. 

## v01.04

First testnet release.