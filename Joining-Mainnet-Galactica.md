# Joining mainnet Galactica

## Getting Started
Make sure the following prerequisites are completed:

- Choose the [proper hardware/server configuration](#hardware-recommended-specifications). See the hardware guide.
- Ensure `gala` is properly installed. See the [installation guide](Installing-Galactica) for a walk-through.
<!-- - Follow the configuration guide to initialize and prepare the node to sync with the network. -->

## Hardware Recommended Specifications:
Recomended Hardware requirements for starting Galactica node
| Type of instance | CPU   | RAM   | Disk*  |
| ---------------- | ----- | ----- | ------ |
| Validator        | 4 cpu | 16 GB | 400 GB |
| Relay            | 4 cpu | 16 GB | 400 GB |

\* Requirements for disk space may increase during network grow
## TLDR

```sh
export MAIN_PATH_HOME=./.galactica
export MAIN_PATH_CONFIG=$MAIN_PATH_HOME/config
export CHAIN_ID=galactica_9000-1
export KEYRING_BACKEND=file
export KEY_NAME=gala_wallet

alias gala="gala --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME"
mkdir galactica-validator
cd $_
gala keys add $KEY_NAME --algo secp256k1
```

## Preparing keys

#### Prepare dir & variables
Before any executing you need to create folder where will keep configurations and keys to wallet
```sh
mkdir galactica-validator
cd $_
```
and export some variables to reuse them later
```sh
export MAIN_PATH_HOME=./
export MAIN_PATH_CONFIG=$MAIN_PATH_HOME/config
export CHAIN_ID=galactica_9000-1
export KEYRING_BACKEND=file
```
Choose name for key
```sh
export KEY_NAME=gala_wallet
```
#### Generate keys
At first you need to create wallet
```sh
gala keys add $KEY_NAME --algo secp256k1
```
After entering command you need to input passphrase for keys, you might need to reenter passphrase for further use
> example output
> ```
> Enter keyring passphrase (attempt 1/3): #
> Re-enter keyring passphrase:
>
> - address: gala16gj4hjxnt9fsmsxuyyma7kvhqz4gue5ylnney4
>   name: gala_wallet
>   pubkey: '{"@type":"/cosmos.crypto.secp256k1.PubKey","key":"AhA8bFj0nrIB7GaTj23Rgw4S+HW0RNZVKMj+eZHa4UE+"}'
>   type: local
>
>
> **Important** write this mnemonic phrase in a safe place.
> It is the only way to recover your account if you ever forget your password.
>
> <<seed phrase here>>
> ```
#### Get your wallet`s address
```sh
gala keys show $KEY_NAME -a --keyring-dir $MAIN_PATH_HOME
```
> example output
> ```
> gala16gj4hjxnt9fsmsxuyyma7kvhqz4gue5ylnney4
> ```
#### Get address for validator
```sh
gala keys show $KEY_NAME --bech val --keyring-dir $MAIN_PATH_HOME
```

> example output
> ```yaml
> - address: galavaloper16gj4hjxnt9fsmsxuyyma7kvhqz4gue5yj6glgu
>    name: gala_wallet
>    pubkey: '{"@type":"/cosmos.crypto.secp256k1.PubKey","key":"AhA8bFj0nrIB7GaTj23Rgw4S+HW0RNZVKMj+eZHa4UE+"}'
>    type: local
> ```

## Get stake tokens for validator

TBD

## Configure gala instance for joining mainnet

TBD
