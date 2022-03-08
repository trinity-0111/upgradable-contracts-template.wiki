This wiki page lists instructions specifically for class EECE 571G, lecture - Upgradable Smart Contract.

## Instructions for localhost

### Pre-requisite:
* Install `npm`, `node`, `yarn`

### Steps
* Download repo
* Run `yarn install` to install all dependencies
* Run `npx hardhat node` in one terminal to spin up a hardhat node
* Run `npm run deploy-localhost`, it should deploy to your localhost. 
* Update `proxyAddress`'s value to the newly deployed `Upgradable` contract address in `read.ts` file.
* Run `npm run read-localhost`, you will see data from the contract, including its version that should have value 1.
* Update `proxyAddress`'s value to the newly deployed `Upgradable` contract address in `upgrade.ts` file.
* Run `npm run upgrade-localhost` to upgrade contract `Upgradable` to `UpgradableV2`
* Run `npm run read-localhost`, you will see its version is updated to 2 while other data aren't changed (by choice).

## Instructions for Ropsten Testnet
### Pre-requisite:
* Install `npm`, `node`, `yarn`
* [Infura](https://infura.io/) or [Alchemy](https://www.alchemy.com/) account
* [Etherscan account](https://etherscan.io) and API key
* A wallet with Rospten ETH

### Steps
* Download repo
* Run `yarn install` to install all dependencies
* Create a new `.env` file in project root directory with credentials (follow `.env.example`).
* Run `npm run deploy`, it should deploy to your localhost. 
* Update `proxyAddress`'s value to the newly deployed `Upgradable` contract address in `read.ts` file.
* Run `npm run read`, you will see data from the contract, including its version that should have value 1.
* Update `proxyAddress`'s value to the newly deployed `Upgradable` contract address in `upgrade.ts` file.
* Run `npm run upgrade` to upgrade contract `Upgradable` to `UpgradableV2`
* Run `npm run read`, you will see its version is updated to 2 while other data aren't changed (by choice).
