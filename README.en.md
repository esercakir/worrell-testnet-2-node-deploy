🇬🇧 English | [🇹🇷 Türkçe](README.md)

# Worrell Testnet-2 Node Setup

Official sources:

- https://github.com/worrellchain/worrell
- https://github.com/worrellchain/networks/tree/main/worrell-testnet-2

| Field | Value |
|---|---|
| Chain ID | `worrell-testnet-2` |
| Binary | `worrelld` v0.2.0 (`worrelld-t2`) |
| Genesis SHA256 | `ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a` |
| Min gas price | `0.025uworrell` |
| Service / home | `worrelld-t2` / `~/.worrell-testnet-2` |
| Ports | P2P 47656, RPC 47657, API 47317, gRPC 47090 |

> ⚠️ **Do not install v0.3.0-rc1.** It is for internal testing only. The current binary is **v0.2.0**; no upgrade is scheduled.

## Hardware requirements

Ubuntu, 2 vCPU, 8 GB RAM, 100 GB SSD, publicly reachable P2P port.

## 1. Install dependencies

```bash
sudo apt update && sudo apt install -y curl jq git tar wget
```

## 2. Set variables

Replace `ESERCKR` with your moniker.

```bash
echo 'export T2_HOME=$HOME/.worrell-testnet-2' >> ~/.bash_profile
echo 'export MONIKER=ESERCKR' >> ~/.bash_profile
source ~/.bash_profile
```

## 3. Install the binary

Installed as `worrelld-t2` so it does not clash with the testnet-1 binary. On ARM, use the `arm64` package from the official guide.

```bash
cd $HOME
wget https://github.com/worrellchain/worrell/releases/download/v0.2.0/v0.2.0_linux_amd64.tar.gz
echo "1ccccd39d57467236a2f64ee4809fee4de3cc3f1bc02c47e3e22aa9c6b414c76  v0.2.0_linux_amd64.tar.gz" | sha256sum -c -
mkdir -p t2-tmp && tar -xzf v0.2.0_linux_amd64.tar.gz -C t2-tmp
sudo install -m 755 t2-tmp/worrelld /usr/local/bin/worrelld-t2
rm -rf t2-tmp v0.2.0_linux_amd64.tar.gz
worrelld-t2 version
```

## 4. Initialize the node

> If you installed before, do not delete your `priv_validator_key.json`.

```bash
worrelld-t2 init $MONIKER --chain-id worrell-testnet-2 --default-denom uworrell --home $T2_HOME
worrelld-t2 config set client chain-id worrell-testnet-2 --home $T2_HOME
worrelld-t2 config set client keyring-backend test --home $T2_HOME
worrelld-t2 config set client node tcp://127.0.0.1:47657 --home $T2_HOME
```

## 5. Download genesis

```bash
curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/genesis.json -o $T2_HOME/config/genesis.json
echo "ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a  $T2_HOME/config/genesis.json" | sha256sum -c -
```

Do not continue unless you see `OK`.

## 6. Set ports

First check that the ports are free:

```bash
for p in 47656 47657 47658 47660 47060 47317 47090; do echo -n "$p: "; ss -ltn | grep -q ":$p " && echo IN_USE || echo FREE; done
```

```bash
sed -i \
  -e 's|^proxy_app = .*|proxy_app = "tcp://127.0.0.1:47658"|' \
  -e 's|^laddr = "tcp://127.0.0.1:26657"|laddr = "tcp://127.0.0.1:47657"|' \
  -e 's|^laddr = "tcp://0.0.0.0:26656"|laddr = "tcp://0.0.0.0:47656"|' \
  -e 's|^pprof_laddr = .*|pprof_laddr = "localhost:47060"|' \
  -e 's|^prometheus_listen_addr = .*|prometheus_listen_addr = ":47660"|' $T2_HOME/config/config.toml
sed -i \
  -e 's|^address = "tcp://localhost:1317"|address = "tcp://localhost:47317"|' \
  -e 's|^address = "localhost:9090"|address = "localhost:47090"|' $T2_HOME/config/app.toml
sudo ufw allow 47656/tcp
```

## 7. Peers and gas price

```bash
PEERS=$(curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/peers.txt | paste -sd, -)
sed -i "s|^persistent_peers = .*|persistent_peers = \"$PEERS\"|" $T2_HOME/config/config.toml
sed -i 's|^minimum-gas-prices = .*|minimum-gas-prices = "0.025uworrell"|' $T2_HOME/config/app.toml
```

## 8. Pruning and indexer

```bash
sed -i \
  -e 's|^pruning = .*|pruning = "custom"|' \
  -e 's|^pruning-keep-recent = .*|pruning-keep-recent = "100"|' \
  -e 's|^pruning-interval = .*|pruning-interval = "20"|' $T2_HOME/config/app.toml
sed -i 's|^indexer = .*|indexer = "null"|' $T2_HOME/config/config.toml
```

## 9. systemd service

```bash
sudo tee /etc/systemd/system/worrelld-t2.service > /dev/null <<EOF
[Unit]
Description=Worrell testnet-2
After=network-online.target

[Service]
User=$USER
ExecStart=/usr/local/bin/worrelld-t2 start --home $T2_HOME
Restart=on-failure
RestartSec=3
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable worrelld-t2
```

## 10. State sync (recommended)

For a **new** node only. The two hashes **must match**:

```bash
RPC1=https://worrell-rpc-t2.crptcpchk.com
RPC2=https://worrell-testnet2-rpc.bonynode.online
LATEST=$(curl -s $RPC1/block | jq -r .result.block.header.height)
HEIGHT=$(( (LATEST - 2000) / 1000 * 1000 ))
HASH=$(curl -s "$RPC1/block?height=$HEIGHT" | jq -r .result.block_id.hash)
HASH2=$(curl -s "$RPC2/block?height=$HEIGHT" | jq -r .result.block_id.hash)
echo "$HEIGHT"; echo "$HASH"; echo "$HASH2"
```

If they match:

```bash
sed -i "/^\[statesync\]/,/^\[blocksync\]/ {
  s|^enable = .*|enable = true|
  s|^rpc_servers = .*|rpc_servers = \"$RPC1,$RPC2\"|
  s|^trust_height = .*|trust_height = $HEIGHT|
  s|^trust_hash = .*|trust_hash = \"$HASH\"|
}" $T2_HOME/config/config.toml
```

If the node has already run (log says `Found local state with non-zero height, skipping state sync`), reset the chain data. Keys and config are kept:

```bash
sudo systemctl stop worrelld-t2
cp $T2_HOME/data/priv_validator_state.json $HOME/t2_state.backup
worrelld-t2 comet unsafe-reset-all --keep-addr-book --home $T2_HOME
cp $HOME/t2_state.backup $T2_HOME/data/priv_validator_state.json
```

Skip this step to sync from genesis instead.

## 11. Start and follow logs

```bash
sudo systemctl restart worrelld-t2
sudo journalctl -u worrelld-t2 -f -o cat
```

`Ctrl+C` leaves the log; the node keeps running. Sync status:

```bash
worrelld-t2 status --home $T2_HOME | jq '.sync_info | {latest_block_height, catching_up}'
```

Do not create a validator before `catching_up: false`.

## 12. Wallet

New wallet:

```bash
worrelld-t2 keys add validator-key --home $T2_HOME
```

Import an existing wallet:

```bash
worrelld-t2 keys add validator-key --recover --home $T2_HOME
```

```bash
worrelld-t2 keys show validator-key -a --home $T2_HOME
```

Type the mnemonic only at the prompt. The `test` keyring is unencrypted; testnet only.

## 13. Get tokens

**The faucet is currently closed.** When open (100 WORRELL per request):

```bash
curl -X POST http://144.91.82.147:4500 -H 'Content-Type: application/json' -d "{\"address\":\"$(worrelld-t2 keys show validator-key -a --home $T2_HOME)\"}"
```

```bash
worrelld-t2 query bank balances $(worrelld-t2 keys show validator-key -a --home $T2_HOME) --home $T2_HOME
```

## 14. Create the validator

```bash
cat > $HOME/validator.json <<EOF
{
  "pubkey": $(worrelld-t2 comet show-validator --home $T2_HOME),
  "amount": "95000000uworrell",
  "moniker": "$MONIKER",
  "identity": "",
  "website": "https://eserckr.xyz",
  "security": "",
  "details": "",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1000000"
}
EOF
```

```bash
worrelld-t2 tx staking create-validator $HOME/validator.json --from validator-key --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell --home $T2_HOME
```

```bash
worrelld-t2 query staking validator $(worrelld-t2 keys show validator-key --bech val -a --home $T2_HOME) --home $T2_HOME
```

You should see `BOND_STATUS_BONDED`.

## 15. Additional delegation

Replace `<AMOUNT>`; keep some balance for fees.

```bash
worrelld-t2 tx staking delegate $(worrelld-t2 keys show validator-key --bech val -a --home $T2_HOME) <AMOUNT>uworrell --from validator-key --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell --home $T2_HOME
```

## 16. Monitoring and unjail

```bash
worrelld-t2 query slashing signing-info $(worrelld-t2 comet show-address --home $T2_HOME) --home $T2_HOME
```

If jailed (after at least 12 hours):

```bash
worrelld-t2 tx slashing unjail --from validator-key --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell --home $T2_HOME
```

## 17. Back up the key

```bash
mkdir -p $HOME/key-backup-t2 && cp $T2_HOME/config/priv_validator_key.json $HOME/key-backup-t2/
```

Also keep a copy somewhere safe off the server.

## Security notes

- Never share or commit `priv_validator_key.json`, `node_key.json` or your mnemonic.
- Never run the same consensus key on two nodes (double sign, 5% slash).
