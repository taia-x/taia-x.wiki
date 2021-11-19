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



