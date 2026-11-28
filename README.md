# learnweb3

Coursework from the [LearnWeb3](https://learnweb3.io/) tracks, kept as one repository of small standalone projects. The folders follow the track names used by the course (`freshman`, `sophomore`, `junior`, `senior`). The apps and contracts are the Crypto Devs / LW3Punks series and the later security exercises: the UI copy says "LearnWeb3", `LW3Punks` is described as an NFT collection for LearnWeb3 students, and `sophomore/Whitelist-Dapp/README.md` points at a LearnWeb3 lesson.

There is no root `package.json`. Install and run each project from its own directory. Nested `README.md` files are the stock Hardhat or `create-next-app` templates, except that Whitelist lesson link. This file is the one that matches the code.

This repository has no `LICENSE` file. Solidity sources carry their own SPDX identifiers (usually MIT; `sophomore/Whitelist-Dapp/hardhat-tutorial/contracts/Whitelist.sol` is `Unlicense`).

## Layout

| Track | Path | What it is |
| --- | --- | --- |
| Freshman | `freshman/firstDapp` | Single-page mood diary (HTML + one Solidity file) |
| Freshman | `freshman/erc20` | One ERC-20 contract, no toolchain |
| Freshman | `freshman/NFT-Tutorial` | Hardhat ERC-721 (`GameItem`) |
| Sophomore | `sophomore/Whitelist-Dapp` | Whitelist contract + Next.js app |
| Sophomore | `sophomore/NFT-Collection` | Crypto Devs ERC-721 + minting site |
| Sophomore | `sophomore/ICO` | Crypto Dev Token ERC-20 + ICO site |
| Sophomore | `sophomore/DAO-Tutorial` | NFT-gated DAO + governance site |
| Sophomore | `sophomore/DEX` | ETH / Crypto Dev token exchange + swap site |
| Junior | `junior/NFT-IPFS` | LW3Punks ERC-721 (IPFS metadata) + minting site |
| Junior | `junior/ENS` | Next.js page that shows an ENS name |
| Junior | `junior/ceramic-tutorial` | Ceramic / Self.ID profile demo |
| Junior | `junior/RandomWinnerGame` | Chainlink VRF winner-picker contract |
| Senior | `senior/*` | Hardhat exercises (attacks, Merkle whitelist, meta-transactions, upgrades, flash loans, Flashbots) |

The sophomore projects follow the course order: whitelist, then the NFT collection, then the token, DAO, and exchange. Later deploy scripts do not look up earlier deployments. They import the addresses already written in each project's `constants` file (the same addresses the websites use).

## Prerequisites

- Node.js and npm. Every JavaScript project has a `package-lock.json`. Nothing in the repo pins a Node version.
- For a contract project: the Hardhat dependencies in that project's `package.json` (installed locally; Hardhat is not global).
- For a website: a browser wallet that injects `window.ethereum`. The pages connect with Web3Modal; the code comments call that wallet MetaMask.
- A `.env` file in any Hardhat project whose `hardhat.config.js` calls `dotenv`. Nothing in the repo commits real secrets. The only example file is `senior/flashbots/hardhat/.env.example`.

The frontends and Hardhat networks name Ropsten, Rinkeby, Goerli, or Polygon Mumbai. Deploy and wallet flows use those networks as written. The flash-loan test is different: it forks whatever RPC is in `QUICKNODE_RPC_URL` and uses the Polygon addresses in `senior/flashLoans/config.js`.

## Running a Hardhat project

From the directory that contains `hardhat.config.js` and `package.json`:

```bash
npm install
npx hardhat compile
```

`npm test` is the same placeholder in every `package.json`:

```bash
echo "Error: no test specified" && exit 1
```

It does not run the contracts. Projects that contain a `test/` directory are run with:

```bash
npx hardhat test
```

Deploy scripts that actually deploy the project's contracts are started with Hardhat. Pass the network name from that folder's `hardhat.config.js`:

```bash
npx hardhat run scripts/deploy.js --network <network>
```

Create `.env` next to `hardhat.config.js` before a networked deploy. Names only:

| Project | Network in config | Environment variables |
| --- | --- | --- |
| `freshman/NFT-Tutorial` | `rinkeby` | `ALCHEMY_API_KEY_URL`, `RINKEBY_PRIVATE_KEY` |
| `sophomore/Whitelist-Dapp/hardhat-tutorial` | `goerli` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY` |
| `sophomore/NFT-Collection/hardhat-tutorial` | `goerli` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY` |
| `sophomore/ICO/hardhat-tutorial` | `goerli` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY` |
| `sophomore/DEX/hardhat-tutorial` | `goerli` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY` |
| `sophomore/DAO-Tutorial/hardhat-tutorial` | `goerli` | `ALCHEMY_API_KEY_URL`, `PRIVATE_KEY` |
| `junior/NFT-IPFS/hardhat` | `mumbai` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY` |
| `junior/RandomWinnerGame/hardhat-tutorial` | `mumbai` | `QUICKNODE_HTTP_URL`, `PRIVATE_KEY`, `POLYGONSCAN_KEY` |
| `senior/flashbots/hardhat` | `goerli` | `QUICKNODE_RPC_URL`, `PRIVATE_KEY`, `QUICKNODE_WS_URL` |
| `senior/flashLoans` | in-process Hardhat fork | `QUICKNODE_RPC_URL` |

Other Hardhat folders do not read environment variables. Their tests deploy to Hardhat's built-in network.

Several senior `scripts/deploy.js` files are still the default Hardhat sample: they call `getContractFactory("Lock")`, and there is no `Lock` contract in those projects. Those scripts are called out below. Use `npx hardhat test` there.

## Running a Next.js app

From the app directory (`my-app`, or `junior/ceramic-tutorial`):

```bash
npm install
npm run dev
```

`package.json` scripts are `dev`, `build`, `start`, and `lint`. The Next.js templates in the repo say the dev server is [http://localhost:3000](http://localhost:3000).

Contract addresses used by the sites are hardcoded in each app's `constants` file (see [Addresses in the repo](#addresses-in-the-repo)). They are not environment variables.

## Freshman

### `freshman/firstDapp`

A mood diary. `mood.sol` is `MoodDiary` (Solidity `^0.8.1`): `setMood(string)` and `getMood()`. There is no Hardhat project and no `package.json`.

`index.html` is titled "My First dApp". It loads ethers 5.2 from `cdn.ethers.io`, requests accounts from `window.ethereum`, and uses the provider network name `ropsten`. The page talks to `0x8B6A283b4CA6Cc8a59E1Db61320b7C5272cc2972`. Open `index.html` in a browser; there is no install or build step in the repo.

### `freshman/erc20`

`LW3Token.sol` only. `LW3Token` is an OpenZeppelin ERC-20. The import is a GitHub URL (`openzeppelin-contracts` `ERC20.sol` on `master`), which is the Remix style, not a local `npm` dependency. The constructor takes a name and symbol and mints `10 * 10**18` tokens to the deployer. There is no compile or deploy script in the repo.

### `freshman/NFT-Tutorial`

Hardhat project. `contracts/NFTee.sol` defines `GameItem`, an ERC-721 named "GameItem" (`ITM`) that mints token id `1` to the deployer. Compiler setting in `hardhat.config.js` is Solidity `0.8.9`. Dependencies: Hardhat toolbox, OpenZeppelin contracts, `dotenv`.

```bash
cd freshman/NFT-Tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network rinkeby
```

`scripts/deploy.js` deploys `GameItem` and prints `NFT Contract Address`. There is no `test/` directory. Put `ALCHEMY_API_KEY_URL` and `RINKEBY_PRIVATE_KEY` in `.env`. No `.env.example` is checked in.

## Sophomore

Each of these has `hardhat-tutorial/` (contracts) and `my-app/` (Next.js, ethers, Web3Modal). The sites require chain id `5` and tell the user to switch to Goerli. Hardhat's network name for these projects is `goerli`.

### `sophomore/Whitelist-Dapp`

`Whitelist` stores up to `maxWhitelistedAddresses` addresses. `scripts/deploy.js` deploys it with `10` and prints `Whitelist Contract Address`. `addAddressToWhitelist()` adds `msg.sender` once, until the cap is reached. Compiler: Solidity `0.8.9`.

```bash
cd sophomore/Whitelist-Dapp/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network goerli
```

The site (`npm run dev` in `my-app`) is titled "Whitelist Dapp" and joins the whitelist at `WHITELIST_CONTRACT_ADDRESS` in `my-app/constants/index.js`.

### `sophomore/NFT-Collection`

`CryptoDevs` is an `ERC721Enumerable` named "Crypto Devs" (`CD`). Price is `0.01 ether`, `maxTokenIds` is `20`, and the owner can pause the contract. `startPresale()` opens a whitelist presale that lasts 5 minutes (`presaleMint`). After that, `mint` is public. One token is minted per transaction. The constructor takes a metadata base URI and a whitelist contract.

`constants/index.js` sets:

- `WHITELIST_CONTRACT_ADDRESS` to the whitelist address also used by the Whitelist site
- `METADATA_URL` to `https://learnweb3-dennisahlqvist.vercel.app/api/`

`scripts/deploy.js` passes both into `CryptoDevs`. Compiler: Solidity `0.8.4`.

```bash
cd sophomore/NFT-Collection/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network goerli
```

The site mints against `NFT_CONTRACT_ADDRESS` in `my-app/constants/index.js`. `pages/api/[tokenId].js` returns metadata named `Crypto Dev #<id>` and loads images from `https://raw.githubusercontent.com/LearnWeb3DAO/NFT-Collection/main/my-app/public/cryptodevs/`.

### `sophomore/ICO`

`CryptoDevToken` is an ERC-20 named "Crypto Dev Token" (`CD`), owned, and constructed with the Crypto Devs NFT address.

- `tokenPrice` is `0.001 ether`
- `maxTotalSupply` is `10000 * 10**18`
- `mint(amount)` sells tokens for ETH
- `claim()` mints `10 * 10**18` tokens per unclaimed Crypto Dev NFT held by the caller
- `withdraw()` sends the contract's ETH to the owner

Compiler: Solidity `0.8.4`. `scripts/deploy.js` reads `CRYPTO_DEVS_NFT_CONTRACT_ADDRESS` from `constants/index.js` and prints `Crypto Devs Token Contract Address`.

```bash
cd sophomore/ICO/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network goerli
```

The ICO site ("Welcome to Crypto Devs ICO!") mints and claims using `NFT_CONTRACT_ADDRESS` and `TOKEN_CONTRACT_ADDRESS` in `my-app/constants/index.js`.

### `sophomore/DAO-Tutorial`

Two contracts:

- `FakeNFTMarketplace` sells fake token ids for `0.1 ether` (`purchase`, `getPrice`, `available`).
- `CryptoDevsDAO` is `Ownable`. NFT holders can `createProposal`, `voteOnProposal`, and `executeProposal`. Execution buys from the marketplace. `withdrawEther` is owner-only.

`scripts/deploy.js` deploys the marketplace, then deploys the DAO with the marketplace address, `CRYPTODEVS_NFT_CONTRACT_ADDRESS` from `constants.js`, and `1` ETH. Compiler: Solidity `0.8.9`. This Hardhat config uses `ALCHEMY_API_KEY_URL` and `PRIVATE_KEY`, not the QuickNode variable used by the other sophomore projects.

```bash
cd sophomore/DAO-Tutorial/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network goerli
```

The site is titled "CryptoDevs DAO" and reads `CRYPTODEVS_DAO_CONTRACT_ADDRESS` and `CRYPTODEVS_NFT_CONTRACT_ADDRESS` from `my-app/constants.js`.

### `sophomore/DEX`

`Exchange` is an ERC-20 liquidity token, "CryptoDev LP Token" (`CDLP`). It is constructed with the Crypto Dev token address and exposes `addLiquidity`, `removeLiquidity`, `ethToCryptoDevToken`, and `cryptoDevTokenToEth`. `getAmountOfTokens` charges the 1% fee described in the contract comments.

`scripts/deploy.js` passes `CRYPTO_DEV_TOKEN_CONTRACT_ADDRESS` from `constants/index.js`. Compiler: Solidity `0.8.4`.

```bash
cd sophomore/DEX/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network goerli
```

The site ("Welcome to Crypto Devs Exchange!") swaps and adds or removes liquidity using `TOKEN_CONTRACT_ADDRESS` and `EXCHANGE_CONTRACT_ADDRESS` in `my-app/constants/index.js`.

None of the sophomore Hardhat projects have a `test/` directory.

## Junior

### `junior/NFT-IPFS`

`LW3Punks` is an `ERC721Enumerable` named "LW3Punks" (`LW3P`). Price is `0.01 ether`, `maxTokenIds` is `10`, the owner can pause, and `mint` issues one token per call. `tokenURI` appends the token id to the base URI. `scripts/deploy.js` deploys with the IPFS base URI `ipfs://Qmbygo38DWF1V8GttM1zy89KzyZTPU2FLUzQtiDvB7q6i5/`. Compiler: Solidity `0.8.4`. Network: `mumbai`.

```bash
cd junior/NFT-IPFS/hardhat
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network mumbai
```

`my-app` requires chain id `80001` (the page tells the user to switch to Mumbai) and mints `NFT_CONTRACT_ADDRESS` from `my-app/constants/index.js`. No Hardhat tests.

### `junior/ENS`

Next.js only. There are no contracts. The page requires Goerli (chain id `5`), connects with Web3Modal, and shows `provider.lookupAddress` for the connected account, or the address if no ENS name is set. The heading reads "Welcome to LearnWeb3 Punks".

```bash
cd junior/ENS/my-app
npm install
npm run dev
```

`pages/index.js` imports `ethers` and `web3modal`, and those packages are not listed in `package.json` (only `next`, `react`, and `react-dom` are).

### `junior/ceramic-tutorial`

Next.js app titled "Ceramic Demo". `pages/_app.js` wraps the app in a Self.ID `Provider` with `ceramic: "testnet-clay"`. The page connects a wallet through Web3Modal with `network: "goerli"`, shows the 3ID, and reads or updates the Ceramic `basicProfile` name.

```bash
cd junior/ceramic-tutorial
npm install
npm run dev
```

Declared dependencies include `@self.id/react`, `@self.id/web`, `ethers`, `key-did-provider-ed25519`, `next`, `react`, `react-dom`, and `web3modal`. The pages import the Self.ID packages, Web3Modal, and `@ethersproject/providers`.

### `junior/RandomWinnerGame`

Hardhat only (no frontend). `RandomWinnerGame` is `Ownable` and a Chainlink `VRFConsumerBase`. The owner calls `startGame(maxPlayers, entryFee)`. Players call `joinGame` with that entry fee. When the player list is full, the contract requests VRF randomness and `fulfillRandomness` sends the contract's ETH to `players[randomness % players.length]`.

`scripts/deploy.js` deploys with `VRF_COORDINATOR`, `LINK_TOKEN`, `KEY_HASH`, and `FEE` from `constants/index.js`, waits 30 seconds, then runs Hardhat's `verify:verify` task. `FEE` is `ethers.utils.parseEther("0.0001")`. Compiler: Solidity `0.8.4`. Network: `mumbai`. `POLYGONSCAN_KEY` is the Polygonscan API key in the `etherscan.apiKey.polygonMumbai` config.

```bash
cd junior/RandomWinnerGame/hardhat-tutorial
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network mumbai
```

No `test/` directory. Dependencies include `@chainlink/contracts`, OpenZeppelin contracts, and `dotenv`.

## Senior

These are local Hardhat exercises unless noted. Compiler settings are Solidity `0.8.17` except where a project section says otherwise. From the project directory (the one with `package.json`): `npm install`, `npx hardhat compile`, `npx hardhat test`.

`scripts/deploy.js` in `reEntrancy`, `randomness`, `denialOfService/hardhat`, `delegatecall`, `malicious-contracts/hardhat`, `merkleTrees`, `meta-transactions/hardhat`, and `upgradeable-contracts/hardhat` still deploys a sample `Lock` contract that is not in the repo. Do not use those scripts to deploy the contracts described here. `txOrigin` and `accessingPrivateData` have no deploy script. Tests deploy the contracts themselves.

### `senior/reEntrancy`

`GoodContract` records deposits in `balances` and, in `withdraw`, sends ETH with `call` before it updates that balance. `BadContract.attack` deposits and withdraws; its `receive` calls `withdraw` again while `GoodContract` still has a balance. Test: `test/attack.js`.

### `senior/randomness`

`Game` takes a payable guess. The contract comments say the number is derived from `blockhash` and `block.timestamp`. `Attack.attack` recomputes that value and calls `guess`. Test: `test/attack.js`.

### `senior/txOrigin`

`Good.setOwner` requires `tx.origin == owner`. `Attack.attack` calls `setOwner` with the attack contract's address. Test: `senior/txOrigin/hardhat/test/attack.js`. Run commands from `senior/txOrigin/hardhat`.

### `senior/denialOfService`

`Good.setCurrentAuctionPrice` refunds `currentWinner` before storing a higher bid. `Attack.attack` places a bid. `Attack` has no `receive` or `fallback`, so a later refund `call` can fail and the auction does not move on. The test is `senior/denialOfService/hardhat/test/attack.js`, and its title says that after `Attack` is the winner, nobody else can become the winner. Run commands from `senior/denialOfService/hardhat`. `hardhat.config.js` requires `@nomicfoundation/hardhat-toolbox`, which is not listed in that project's `package.json` (`devDependencies` are Hardhat, `hardhat-ethers`, `hardhat-waffle`, waffle, ethers, and chai).

### `senior/accessingPrivateData`

`Login` stores a `bytes32` username and password in private variables (the comments label them slot 0 and slot 1). There are no getters. `test/attack.js` deploys `Login` with `"test"` / `"password"` and reads the strings back with `getStorageAt` on slots `0` and `1`.

### `senior/delegatecall`

`Helper.setNum` writes `num`. `Good.setNum` `delegatecall`s that function on whatever address was stored as `helper`. `Attack` uses the same storage layout (`helper`, `owner`, `num`) and `attack` passes its own address through `setNum`, then calls `setNum(1)`. Test: `test/attack.js`.

### `senior/malicious-contracts`

`Good` is constructed with a helper address and forwards `isUserEligible` and `addUserToList` to it. `Helper` records eligibility in a mapping. `Malicious` has the same two function names, but `isUserEligible` returns true only for `Malicious`'s constructor sender. Test: `senior/malicious-contracts/hardhat/test/attack.js`. Run commands from `senior/malicious-contracts/hardhat`.

### `senior/merkleTrees`

`Whitelist` stores a `merkleRoot`. `checkInWhitelist(proof, maxAllowanceToMint)` builds a leaf with `keccak256(abi.encode(msg.sender, maxAllowanceToMint))` and verifies it with OpenZeppelin `MerkleProof`. `test/merkle-root.js` builds a tree with `merkletreejs` and `keccak256`. Compiler setting is `0.8.17`; the contract pragma is `^0.8.4`. Dependencies: OpenZeppelin contracts, `keccak256`, `merkletreejs`.

### `senior/meta-transactions`

`RandomToken` is an ERC-20 with `freeMint`. `TokenSender.transfer` takes a signature over sender, amount, recipient, token, and nonce (via OpenZeppelin ECDSA). A signed hash can be used only once (`executed`). `getHash` is the hash the signer covers. Test: `senior/meta-transactions/hardhat/test/metatxn-test.js` (`MetaTokenTransfer`). Compiler setting: Solidity `0.8.18`. Run commands from `senior/meta-transactions/hardhat`.

### `senior/upgradeable-contracts`

`LW3NFT` is a UUPS ERC-721 (`ERC721Upgradeable`, `OwnableUpgradeable`). `initialize` sets the name and symbol to `LW3NFT` and mints token id `1` to the caller. `_authorizeUpgrade` is `onlyOwner`. `LW3NFT2` adds `test()`, which returns `"upgraded"`. `test/proxy-test.js` is named `ERC721 Upgradeable` and uses `@openzeppelin/hardhat-upgrades`. Dependencies: `@openzeppelin/contracts-upgradeable` and `@openzeppelin/hardhat-upgrades`. Run commands from `senior/upgradeable-contracts/hardhat`.

### `senior/flashLoans`

`FlashLoanExample` extends Aave V3 `FlashLoanSimpleReceiverBase`. `createFlashLoan(asset, amount)` calls `POOL.flashLoanSimple`. `executeOperation` approves `amount + premium` back to the pool. The contract comment says to do things like arbitrage there; the function only approves repayment and emits `Log`. Compiler: Solidity `0.8.10`.

`hardhat.config.js` forks `QUICKNODE_RPC_URL` (put that in `.env`; there is no `.env.example` here). There is no deploy script. The test impersonates the whale in `config.js`, transfers `2000` DAI to the contract, and borrows `1000` DAI.

Addresses and comments in `config.js`, plus the comment in `test/deploy.js`:

| Name | Address | What the repo says |
| --- | --- | --- |
| `DAI` | `0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063` | "Mainnet DAI Address" |
| `DAI_WHALE` | `0xdfD74E3752c187c4BA899756238C76cbEEfa954B` | an address with a lot of DAI on Polygon mainnet |
| `POOL_ADDRESS_PROVIDER` | `0xa97684ead0e402dc232d5a977953df7ecbab3cdb` | "Mainnet Pool contract address"; the test comment points at Aave's Polygon V3 pool address provider docs |

```bash
cd senior/flashLoans
npm install
npx hardhat test
```

### `senior/flashbots`

`FakeNFT` is an ERC-721 named "FAKE" (`FAKE`). `mint` costs `0.01 ether` and increments `tokenId` starting at `1`. Compiler: Solidity `0.8.17`. Network: `goerli`.

`scripts/flashbots.js` deploys `FakeNFT`, opens a QuickNode WebSocket on Goerli, and on each block sends a Flashbots bundle through `https://relay-goerli.flashbots.net`. The bundled transaction is an EIP-1559 call to `mint` with chain id `5` (the script comment says that is Goerli) and value `0.01` ETH. There is no `test/` directory and no `scripts/deploy.js`.

Copy `senior/flashbots/hardhat/.env.example` to `.env` and fill in `QUICKNODE_RPC_URL`, `PRIVATE_KEY`, and `QUICKNODE_WS_URL`.

```bash
cd senior/flashbots/hardhat
npm install
npx hardhat compile
npx hardhat run scripts/flashbots.js --network goerli
```

## Addresses in the repo

These are the addresses hardcoded in app constants, deploy constants, or `freshman/firstDapp/index.html`. Frontends that check chain id `5` call that network Goerli. The LW3Punks site checks chain id `80001` and calls it Mumbai.

| Address | Where it is set | Used as |
| --- | --- | --- |
| `0x8B6A283b4CA6Cc8a59E1Db61320b7C5272cc2972` | `freshman/firstDapp/index.html` | `MoodDiary` on the provider network `ropsten` |
| `0x7d3AE18D5884d823FC6FDc436Dca7360B678A6FB` | Whitelist `my-app/constants`, NFT-Collection `hardhat-tutorial/constants` | Whitelist contract (Goerli site) |
| `0x66dDB4BD6CB1724f2090AB78eA61004894fec8C6` | NFT-Collection `my-app/constants`, ICO constants, DAO constants | Crypto Devs NFT (Goerli sites) |
| `0x7c68D107C953bF9EbFcd5d8772Fa2a4d67F27218` | ICO `my-app/constants`, DEX constants | Crypto Dev token |
| `0xAf8B5A45dB45824e491869F95afDff41DBaF3c78` | DEX `my-app/constants` | Exchange |
| `0x33bdba9444b1E67F18531703eCA211Ea52ad2a8E` | DAO `my-app/constants.js` | CryptoDevs DAO |
| `0xd5fFb2C8bE0061FEEBe5b2aa3EcAeFbA490540a0` | `junior/NFT-IPFS/my-app/constants` | LW3Punks (Mumbai site) |
| `0x326C977E6efc84E512bB9C30f76E30c160eD06FB` | RandomWinnerGame `constants/index.js` | `LINK_TOKEN` constructor argument |
| `0x8C7382F9D8f56b33781fE506E897a4F1e2d17255` | RandomWinnerGame `constants/index.js` | `VRF_COORDINATOR` constructor argument |

`KEY_HASH` in that same RandomWinnerGame constants file is `0x6e75b569a01ef56d18cab6a8e71e6600d6ce853834d4a5748b720d06f878b3a4`. Flash-loan addresses are in the [flash loans](#seniorflashloans) section.

## Tech stack

- Solidity `0.8.x` (the pragma and the `solidity` field in each `hardhat.config.js` differ by project; the project sections above use the config value)
- Hardhat, with the toolbox or waffle packages declared in each `package.json`
- OpenZeppelin Contracts, plus `contracts-upgradeable` and `hardhat-upgrades` in `senior/upgradeable-contracts`
- ethers (v5 APIs such as `ethers.utils` and `@ethersproject/providers`) and Web3Modal
- Next.js pages router and React (`npm run dev`, `build`, `start`, `lint`)
- Chainlink VRF (`@chainlink/contracts`) in RandomWinnerGame
- Aave V3 (`@aave/core-v3`) in the flash-loan example
- `@flashbots/ethers-provider-bundle` in the Flashbots script
- Ceramic testnet (`testnet-clay`) via `@self.id/react` and `@self.id/web`
- `merkletreejs` and `keccak256` in the Merkle tree tests
- `dotenv` for the Hardhat configs that read a local `.env`
