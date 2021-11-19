# FA2
We can differentiate three implementation patterns:

* monolith,
* wrapper, and
* transfer hook.

![](https://miro.medium.com/max/1400/0*8FmB1nEUfjRuDe9y)

In a **monolith smart contract implementation**, the permissions are included in the FA2 token contract. This is often considered as the most viable option for Tezos when considering gas efficiency because calls to a single contract are more efficient. Monolith architectures do have disadvantages: They are less modular and permissioning is less flexible. In addition, upgrading the permissioning often requires re-deploying the smart contract or a migration. 

In a **wrapper implementation**, the separate wrapper contract applies permissions by forwarding calls to the main contract, which manages the token ledger. Wrappers allow for modularity and extending the functionalities of the main token contract. Moreover, they allow for easier upgrades and replacements. Wrapper approaches can lead to fragmentation and increase complexity.

When using **transfer hooks**, the main token contract calls another contract, which includes the permissioning specifications, i.e. "permissioning policies". Its main benefits are a separation of concerns, granular permissioning rules, and the possibility to upgrade permissions. At the same time, transfer hooks bring gas limitation concerns, as do wrappers. Hooks are trickier security-wise and are much more gas expensive than wrappers. Additionally, permissioning policies are more complex and the contract size increases with contract use because of increasing permissioning policies.

## FA2 Entry Points and Data Structures 

FA2 formalises token design. Thus, a specific list of entry points and related data structures have to be implemented.
Therefore, every contract must contain the following entry points:

* Transfer
* Balance_of
* Update_operators

## Implementing Different Token Types With FA2

The FA2 interface is designed to support a wide range of token types and implementations.
This section gives examples of how different types of the FA2 contracts MAY be
implemented and what are the expected properties of such an implementation.

### Single Fungible Token

An FA2 contract represents a single token similar to ERC-20 or FA1.2 standards.

| Property        |   Constrains   |
| :-------------- | :------------: |
| `token_id`      |  Always `0n`   |
| transfer amount | natural number |
| account balance | natural number |
| total supply    | natural number |
| decimals        |     custom     |

### Multiple Fungible Tokens

An FA2 contract may represent multiple tokens similar to ERC-1155 standard.
The implementation can have a fixed predefined set of supported tokens or tokens
can be created dynamically.

| Property        |         Constrains          |
| :-------------- | :-------------------------: |
| `token_id`      |       natural number        |
| transfer amount |       natural number        |
| account balance |       natural number        |
| total supply    |       natural number        |
| decimals        | custom, per each `token_id` |

### Non-fungible Tokens

An FA2 contract may represent non-fungible tokens (NFT) similar to ERC-721 standard.
For each individual non-fungible token the implementation assigns a unique `token_id`.
The implementation MAY support either a single kind of NFTs or multiple kinds.
If multiple kinds of NFT is supported, each kind MAY be assigned a continuous range
of natural number (that does not overlap with other ranges) and have its own associated
metadata.

| Property        |                           Constrains                            |
| :-------------- | :-------------------------------------------------------------: |
| `token_id`      |                         natural number                          |
| transfer amount |                          `0n` or `1n`                           |
| account balance |                          `0n` or `1n`                           |
| total supply    |                          `0n` or `1n`                           |
| decimals        | `0n` or a natural number if a token represents a batch of items |

For any valid `token_id` only one account CAN hold the balance of one token (`1n`).
The rest of the accounts MUST hold zero balance (`0n`) for that `token_id`.

### Mixing Fungible and Non-fungible Tokens

An FA2 contract MAY mix multiple fungible and non-fungible tokens within the same
contract similar to ERC-1155. The implementation MAY chose to select individual
natural numbers to represent `token_id` for fungible tokens and continuous natural
number ranges to represent `token_id`s for NFTs.

| Property        |                         Constrains                          |
| :-------------- | :---------------------------------------------------------: |
| `token_id`      |                       natural number                        |
| transfer amount | `0n` or `1n` for NFT and natural number for fungible tokens |
| account balance | `0n` or `1n` for NFT and natural number for fungible tokens |
| total supply    | `0n` or `1n` for NFT and natural number for fungible tokens |
| decimals        |                           custom                            |



