# Dataset Access Control

In this section we will talked about the process of how a consumer can access the data from a provider of their choice.

## Background

The original idea was to store the encrypted data-set on the IPFS. 
The team supposed of the existance of a cryptographic scheme whose permission could be revoked.
Actually there is a attribute-based encryption (ABE) [[1]](https://en.wikipedia.org/wiki/Attribute-based_encryption) algorithms do fulfill this purposes, however these schemes are still nacent and we couldn't found any implementation for the purpose of Taia-x.
We definitely encourage future investigation on these area.

Although there has being change proposals to the implementation to IPFS, so that the access to certain resources on the network are managed by a smart-contract [[2]](https://ieeexplore.ieee.org/document/8726493), we have concluded that the use of IPFS to store the providers data-set is not adequate due to the fact that the provider loses all control over its own data.  
The provider would have no way to take down uploaded data. 
This would suppose a huge deterrence among providers in the adoption of Taia-x.

## Proposal

we propose a blockchain-based access control which is heavily inspired by the OAuth2.0 authentication process (see following figure).

[[https://github.com/taia-x/taia-x/tree/main/diagrams/data_access/oauth2.png]]

Although this idea is not new (see [[3]](https://arxiv.org/abs/2001.10461)), we proposed a novel aproach in which the token selling smart-contract acts as the verification server and the resource server verifies through a Zero-Knowledge Proof (ZKP) that the requester is the owner of the account which bought the token:

[[https://github.com/taia-x/taia-x/tree/main/diagrams/data_access/offline-zkp.png]]

### Suggested technology
zk-snarks: https://github.com/meilof/pysnark

### Related Issues

- [#104](https://github.com/taia-x/taia-x/issues/104)