## Tezos Overview

Tezos is a public, open-source blockchain protocol relying on a low power consumption and energy-efficient consensus.
It was to designed to keep the best bits from the early blockchains like Bitcoin or Ethereum and overcome their existing defects:

- "hard forks" are highly complex and risky processes to update blockchains by splitting them into two
- the heavy uses of Proof-of-Work consensus is highly energy consuming and concentrate this activity on mining facilities
- the lack of code verifiability of the main smart contract's low-level languages, reducing trust in the reliability of code

### Accounts

Like in Ethereum, Tezos uses 2 types of accounts:

1. Classic accounts with a primary address, to store tez (ꜩ)
2. Smart contract accounts with an address, storing code and tez (ꜩ)

### Gas and Storage Costs

Fee model in Tezos is more complicated than the Ethereum one. The most important bits are:

1. In Tezos, you burn a certain amount of Tez for increasing the size of the stored data. For example, if you add a new entry to a map or replace a string with a longer one, you must burn your Tez tokens.
2. When you call a contract, the transaction spends gas for reading, deserialising and type-checking the storage. Also, a certain amount of gas gets spent for serialising and writing the storage back to the context. In practice, it means that the larger your code and storage are, the more expensive it is to call your contract, regardless of the number of computations performed. If you have big or unbounded containers in storage, you should most probably use big\*map.
3. Emitting internal operations is very expensive in terms of gas: there is a fixed cost of 10000 gas for Tezos.get({contract, entrypoint}) plus the cost of reading, deserialising, and type-checking the parameter of the callee.

### History modes

History modes allow a node to require less disk storage. Indeed, depending on the chosen history mode, some parts of the complete chain history can be deleted as they are not required anymore. Three history modes are provided (Full, Rolling, Archive).

### Main Characteristics

Compared to previous blockchains generation (mainly Bitcoin and Ethereum), Tezos stands out through 3 main characteristics:

- Self-amending governance: avoiding hard forks (e.g. Ethereum / Ethereum Classic)
- LPoS consensus mechanism: consuming far less energy
- Smart contracts codes can be written with "Michelson" language: facilitating Formal Verification

#### Self-amending governance

Tezos is a blockchain that can improve itself over time by using a formalized process of upgrade to its protocol. In practice, it is similar to the structure of a corporation, where shareholders get to vote on a future direction for the corporation.

Many other blockchains do not have any form of formal governance structure. Consequently, new projects are often decided by a small group and imposed on the whole ecosystem. This process can results in hard forks, when participants don't agree with the decisions. This can split the chain into two or more chains that can co-exist and split the community. Self-amendment aims to avoid this scenario, by allowing token holders to vote on the future development of the blockchain.

#### Liquid Proof of Stake (LPoS)

Tezos has developed LPoS, an evolution of Delegated Proof-of-Stake (DPoS) idea. The current version, in the Florence protocol is "Emmy+".

In LPoS, a validator is called a "baker" or an "endorser". As opposed to DPoS, any user can become a validator if he has enough coins. If he doesn't, then he has the choice to delegate. The idea is to dilute even more the activity and to increase inclusion. The focus is more on governance liquidity rather than the network's scalability. The two roles of delegates are simple:

- Bakers: create blocks
- Endorsers: agree on blocks

The needed quantity of tezs to bake or endorse is a useful parameter. Increase it to discourage Sybil attack or 51% attack, decrease it to coordinate cartels or coalitions dissolutions.

A validator needs 8,000ꜩ (one "roll") to take part in the consensus (soon to be lowered to 2,000ꜩ). However, as in DPoS, the reward probability is still proportional to the invested amount. The baking time has cycles, and the tokens are still frozen as bonds during this process.

### Smart Contracts

Michelson is a low-level stack-based language. Therefore its adoption is quite limited because most developers won't take time to learn it. Several Michelson compilers have been developed to avoid this friction and led to several high-level languages closer to developers habits. For example: SmartPy (inspired by Python); LIGO (inspired by Camel with a Pascal-like syntax); or Morley (framework).

#### LIGO

Currently, it offers four flavours of syntaxes:

1. PascaLigo, a syntax inspired by the Pascal language, provides an imperative developer experience.
2. CameLigo, a syntax inspired from OCaml, that allows to write in a functional style.
3. ReasonLigo, a syntax inspired from ReasonML, that builds on the strong points of OCaml but still aims to be familiar JavaScript developers.
4. JsLigo, the latest syntax released, inspired by the popular JavaScript language.

#### Formal Verification

The Tezos blockchain has several advantages over its concurrents. One of them is the formal verification of smart contract.
It consist on:

- describing formal specifications of the expected behavior of the smart contract
- translating the smart contract, its formal specifications and specification of the language itself into a proof assistant language.
- writing a proof. In the proof assistant, one can manually (or assisted by solvers tools) produce a formal proof that the smart contract comply to the given specifications.
- publishing this proof in order to allow anyone to verify automatically that the smart contract comply to its specifications.

### Tezos Improvement Proposals (TZIPs)

Documents that explain how the Tezos blockchain can be improved with new and updated standards and concepts, such as smart contract specifications. Accessible under [https://gitlab.com/tezos/tzip](https://gitlab.com/tezos/tzip)

#### FA1.2 asset smart contracts (TZIP-007)

Implements a ledger that maps identities to balances. This ledger implements token transfer operations, as well as approvals for spending tokens from other accounts.

#### FA2 Multi-Asset Interface (TZIP-012)

Very powerful standard that allows for many forms of tokens. It aims to provide significant expressivity to contract developers, allowing them to create new types of tokens while maintaining a common interface standard for wallet integrators and external developers. Supported token types:

1. fungible (equivalent to ERC-20 on Ethereum),
2. non-fungible (equivalent to ERC-721 on Ethereum),
3. non-transferable (equivalent to ERC-1238 on Ethereum)
4. multi-asset contracts (equivalent to ERC-1151 on Ethereum).

Successor to FA1.2 that only supports fungible tokens.

#### TZIP-016 Contract Metadata (TZIP-016)

Contract metadata provides information that is not directly used for a contract's operation, whether about the contract's code (e.g. its interface, versioning) or the off-chain meaning of its contents (e.g. an artwork corresponding to an NFT). For instance, an FA1.2 (i.e. ERC20-like) token contract may provide, among its metadata fields, a Michelson function “get-balance” which gives an account's current balance from the storage. The author of the contract can store this information on IPFS and add only an IPFS-URI to the contract's storage.

