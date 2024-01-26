# Joining mainnet Galactica

## Getting Started
Make sure the following prerequisites are completed:

- Choose the [proper hardware/server configuration](#hardware-recommended-specifications). See the hardware guide.
- Ensure `gala` is properly installed. See the [installation guide](Installing-Galactica) for a walk-through.
<!-- - Follow the configuration guide to initialize and prepare the node to sync with the network. -->
[tl;dr](#tldr)
## Hardware Recommended Specifications:
Recomended Hardware requirements for starting Galactica node
| Type of instance | CPU   | RAM   | Disk*  |
| ---------------- | ----- | ----- | ------ |
| Validator        | 4 cpu | 16 GB | 400 GB |
| Relay            | 4 cpu | 16 GB | 400 GB |

\* Requirements for disk space may increase during network grow

## Preparing keys

#### Prepare dir & variables
Before any executing you need to create folder where will keep configurations and keys to wallet
```sh
mkdir galactica-validator
cd $_
```
and export some variables to reuse them later
```sh
# set dir for data & configs
export MAIN_PATH_HOME=./
# set dir for configs, by default ~/.galactica
export MAIN_PATH_CONFIG=$MAIN_PATH_HOME/config 
# set chain_id which we will join
export CHAIN_ID=galaandr_41238-41238
# thats how keys will be keeped - in that case in file and encrypted with password
export KEYRING_BACKEND=file
```

#### Generate keys
At first you need to create wallet

Choose name for key, it will be needed if you want to export info from it
```sh
export KEY_NAME=gala_wallet
```
Create key with command:
```sh
galacticad keys add $KEY_NAME --algo secp256k1 --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME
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
galacticad keys show $KEY_NAME -a --keyring-dir $MAIN_PATH_HOME
```
> example output
> ```
> gala16gj4hjxnt9fsmsxuyyma7kvhqz4gue5ylnney4
> ```
#### Get address for validator
```sh
galacticad keys show $KEY_NAME --bech val --keyring-dir $MAIN_PATH_HOME
```

> example output
> ```yaml
> - address: galavaloper16gj4hjxnt9fsmsxuyyma7kvhqz4gue5yj6glgu
>    name: gala_wallet
>    pubkey: '{"@type":"/cosmos.crypto.secp256k1.PubKey","key":"AhA8bFj0nrIB7GaTj23Rgw4S+HW0RNZVKMj+eZHa4UE+"}'
>    type: local
> ```

## Get stake tokens for validator

After you get tokens to your wallet you need to delegate it to validator
```sh
export VALIDATOR_ADDR=$(galacticad keys show $KEY_NAME --bech val -a --keyring-backend file)
export DELEGATE_AMOUNT=13000000
galacticad tx staking delegate $VALIDATOR_ADDR ${DELEGATE_AMOUNT}ugnet --from $KEY_NAME --fees 2000000ugnet --chain-id $CHAIN_ID --keyring-backend file --yes
echo "Check validator ${VALIDATOR_ADDR} delegations..."
galacticad query staking delegations-to $VALIDATOR_ADDR
```

## Configure galacticad instance for joining mainnet

### Initialize configuration for validator

```bash
export VALIDATOR_MONIKER=name_of_validator
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config chain-id $CHAIN_ID
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config keyring-backend file
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config node tcp://0.0.0.0:26657
sed -i.backup "s?moniker = \".*\"?moniker = \"$VALIDATOR_MONIKER\"" $MAIN_PATH_CONFIG/config.toml
```

### Change network parameters in config.toml and app.toml

```bash
sed -i.backup 's?laddr = "tcp://127.0.0.1:26657"?laddr = "tcp://0.0.0.0:26657"?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup 's?proxy_app = "tcp://127.0.0.1:26658"?proxy_app = "tcp://127.0.0.1:26658"?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup 's?cors_allowed_origins = \[\]?cors_allowed_origins = \["*"\]?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup "s?moniker = \".*\"?moniker = \"$VALIDATOR_MONIKER\"?" $MAIN_PATH_CONFIG/config.toml

sed -i.backup '/\[api\]/,+3 s?enable = false?enable = true?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?address = "tcp://localhost:1317"?address = "tcp://0.0.0.0:1317"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?enabled-unsafe-cors = false?enabled-unsafe-cors = true?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?address = "localhost:9090"?address = "0.0.0.0:9090"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup '/\[grpc-web\]/,+3 s?address = "localhost:9091"?address = "0.0.0.0:9091"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?pruning = "default"?pruning = "nothing"?g' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?minimum-gas-prices = ".*"?minimum-gas-prices = "10ugnet"?g' $MAIN_PATH_CONFIG/app.toml
```

### Get `genesis.json` file

Genesis file will be placed in repo

It need to be placed in `$MAIN_PATH_CONFIG/genesis.json`

After that you can start validator node.

## Start validator node

```sh
galacticad start --home ${MAIN_PATH_HOME} --pruning=nothing --metrics --rpc.unsafe --log_level info --json-rpc.enable true --json-rpc.enable-indexer true --json-rpc.api eth,txpool,personal,net,debug,web3 --api.enable
```

Also in Linux you can create systemd unit file `galactica.service` with some edit instead `${}`

```sh
echo > /etc/systemd/system/galactica.service <<EOF
[Unit]
  Description=galactica validator service
[Service]
  WorkingDirectory=${MAIN_PATH_HOME}
  ExecStart=${which gala} start --home ${MAIN_PATH_HOME} --chain-id ${CHAIN_ID} --pruning=nothing --metrics --rpc.unsafe --log_level info --json-rpc.enable true --json-rpc.enable-indexer true --json-rpc.api eth,txpool,personal,net,debug,web3 --api.enable
  Type=simple
## uncomment if you create separate user on server for galactica purpose
#   User=galactica
#   Group=galactica
  Restart=always
[Install]
  WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now galactica.service
```

## TLDR

```sh
mkdir -p gala-validator
cd $_
```
Place a script `validator-init.sh` below

```bash
#!/bin/bash
export MAIN_PATH_HOME=.
export MAIN_PATH_CONFIG=$MAIN_PATH_HOME/config
export CHAIN_ID=galactica_9000-1
export KEYRING_BACKEND=file

alias gala="gallacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME"
echo Create keys for wallet
galacticad keys add $KEY_NAME --algo secp256k1 --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME <<EOF
$KEYS_PASSWORD
$KEYS_PASSWORD
EOF
echo 'Your public main address:'
galacticad keys show $KEY_NAME -a --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME <<EOF
$KEYS_PASSWORD
EOF
echo 'Your validator address to delegate stake tokens:'
galacticad keys show $KEY_NAME --bech val -a --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND --keyring-dir $MAIN_PATH_HOME <<EOF
$KEYS_PASSWORD
EOF
echo Initialize config
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config chain-id $CHAIN_ID
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config keyring-backend file
galacticad --home $MAIN_PATH_HOME --keyring-backend $KEYRING_BACKEND config node tcp://0.0.0.0:26657
echo Changing some parameters in config.yaml and app.yaml
sed -i.backup 's?laddr = "tcp://127.0.0.1:26657"?laddr = "tcp://0.0.0.0:26657"?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup 's?proxy_app = "tcp://127.0.0.1:26658"?proxy_app = "tcp://127.0.0.1:26658"?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup 's?cors_allowed_origins = \[\]?cors_allowed_origins = \["*"\]?g' $MAIN_PATH_CONFIG/config.toml
sed -i.backup "s?moniker = \".*\"?moniker = \"$VALIDATOR_MONIKER\"?" $MAIN_PATH_CONFIG/config.toml

sed -i.backup '/\[api\]/,+3 s?enable = false?enable = true?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?address = "tcp://localhost:1317"?address = "tcp://0.0.0.0:1317"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?enabled-unsafe-cors = false?enabled-unsafe-cors = true?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?address = "localhost:9090"?address = "0.0.0.0:9090"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup '/\[grpc-web\]/,+3 s?address = "localhost:9091"?address = "0.0.0.0:9091"?' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?pruning = "default"?pruning = "nothing"?g' $MAIN_PATH_CONFIG/app.toml
sed -i.backup 's?minimum-gas-prices = ".*"?minimum-gas-prices = "10ugnet"?g' $MAIN_PATH_CONFIG/app.toml
```
After that get genesis.json


To add `galacticad` validator to autostart
```sh
echo > /etc/systemd/system/galactica.service <<EOF
[Unit]
  Description=galactica validator service
[Service]
  WorkingDirectory=${MAIN_PATH_HOME}
  ExecStart=${which gala} start --home ${MAIN_PATH_HOME} --chain-id ${CHAIN_ID} --pruning=nothing --metrics --rpc.unsafe --log_level info --json-rpc.enable true --json-rpc.enable-indexer true --json-rpc.api eth,txpool,personal,net,debug,web3 --api.enable
  Type=simple
## uncomment if you create separate user on server for galactica purpose
#   User=galactica
#   Group=galactica
  Restart=always
[Install]
  WantedBy=network.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now galactica.service
```

Run script with password additional variable
```sh
KEYS_PASSWORD=CHANGEME1 KEY_NAME=gala_wallet VALIDATOR_MONIKER=gala_val1 bash validator-init.sh
```