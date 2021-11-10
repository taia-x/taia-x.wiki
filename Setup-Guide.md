### How to create Tezos address to be used in a wallet

1. Install the `tezos-client` CLI on your OS according to the following artcle: https://assets.tqtezos.com/docs/setup/1-tezos-client/
2. Configure `tezos-client` to use a public test network Tezos node (use one of the nodes, presented in [Useful > Community Nodes](Useful#community-nodes)

```bash
tezos-client --endpoint https://granadanet.api.tez.ie config update
```

Above, we are connecting to the Granadanet testnetwork.

3. Verify that you can run tezos-client and that it points to test network:

```bash
$ tezos-client
Warning:

                 This is NOT the Tezos Mainnet.

           Do NOT use your fundraiser keys on this network.

Usage:
  tezos-client [global options] command [command options]
  tezos-client --help (for global options)
  tezos-client [global options] command --help (for command options)

To browse the documentation:
  tezos-client [global options] man (for a list of commands)
  tezos-client [global options] man -v 3 (for the full manual)

Global options (must come before the command):
  -d --base-dir <path>: client data directory
  -c --config-file <path>: configuration file
  -t --timings: show RPC request times
  --chain <hash|tag>: chain on which to apply contextual commands (possible tags are 'main' and 'test')
  -b --block <hash|tag>: block on which to apply contextual commands (possible tags are 'head' and 'genesis')
  -w --wait <none|<int>>: how many confirmation blocks before to consider an operation as included
  -p --protocol <hash>: use commands of a specific protocol
  -l --log-requests: log all requests to the node
  -A --addr <IP addr|host>: [DEPRECATED: use --endpoint instead] IP address of the node
  -P --port <number>: [DEPRECATED: use --endpoint instead] RPC port of the node
  -S --tls: [DEPRECATED: use --endpoint instead] use TLS to connect to node.
  -E --endpoint <uri>: HTTP(S) endpoint of the node RPC interface; e.g. 'http://localhost:8732'
  -R --remote-signer <uri>: URI of the remote signer
  -f --password-filename <filename>: path to the password filename
  -M --mode <client|mockup>: how to interact with the node
```

4. Create testnet faucet and download the `.json` file at: https://faucet.tzalpha.net/
5. Activate the account using `tezos-client`. The filename is the public key hash of the new account. Inside the file, you can additionally see the mnemonic seed phrase and the password for the account.

```bash
tezos-client activate account alice with ~/Downloads/tz1QLne6uZFxPRdRfJG8msx5RouENpJoRsfP.json
```

6. Finally, by running the following code, you should be able to have some tez in your account balance.

```bash
$ tezos-client get balance for $ALICE_ADDRESS
56828.546322 ꜩ
```

7. (optional) you can send some tez to another account by running the following code. `--burn-cap` specifies the maximum amount of gas being used.

```bash
tezos-client transfer 2000 from tz1den1niGxC9xHXZGdMfbGmXjmMzK2HsDQs to KT1DponBef6kQjnGNRoqXNGtmKyD6WSmCzw4 --burn-cap 0.06425
```

8. You should now be able to see your account at https://granadanet.tzkt.io/ (in case you used the Granadanet testnetwork)

9. Import your account into the Temple wallet by using `Import Account` and the credentials of the `.json`, that were created from the testnetwork faucet.