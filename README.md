[🇬🇧 English](README.en.md) | 🇹🇷 Türkçe

# Worrell Testnet-2 Node Kurulumu

Resmi kaynaklar:

- https://github.com/worrellchain/worrell
- https://github.com/worrellchain/networks/tree/main/worrell-testnet-2

| Alan | Değer |
|---|---|
| Chain ID | `worrell-testnet-2` |
| Binary | `worrelld` v0.2.0 (`worrelld-t2`) |
| Genesis SHA256 | `ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a` |
| Min gas price | `0.025uworrell` |
| Servis / dizin | `worrelld-t2` / `~/.worrell-testnet-2` |
| Portlar | P2P 47656, RPC 47657, API 47317, gRPC 47090 |

> ⚠️ **v0.3.0-rc1 kurmayın.** Yalnızca dahili test içindir. Güncel binary **v0.2.0**, planlanmış yükseltme yok.

## Donanım gereksinimleri

Ubuntu, 2 vCPU, 8 GB RAM, 100 GB SSD, dışarıya açık P2P portu.

## 1. Bağımlılıkları kur

```bash
sudo apt update && sudo apt install -y curl jq git tar wget
```

## 2. Değişkenleri ayarla

`ESERCKR` yerine kendi node isminizi yazın.

```bash
echo 'export T2_HOME=$HOME/.worrell-testnet-2' >> ~/.bash_profile
echo 'export MONIKER=ESERCKR' >> ~/.bash_profile
source ~/.bash_profile
```

## 3. Binary kur

testnet-1 binary'si ile karışmaması için `worrelld-t2` adıyla kurulur. ARM sunucuda resmi rehberdeki `arm64` paketini kullanın.

```bash
cd $HOME
wget https://github.com/worrellchain/worrell/releases/download/v0.2.0/v0.2.0_linux_amd64.tar.gz
echo "1ccccd39d57467236a2f64ee4809fee4de3cc3f1bc02c47e3e22aa9c6b414c76  v0.2.0_linux_amd64.tar.gz" | sha256sum -c -
mkdir -p t2-tmp && tar -xzf v0.2.0_linux_amd64.tar.gz -C t2-tmp
sudo install -m 755 t2-tmp/worrelld /usr/local/bin/worrelld-t2
rm -rf t2-tmp v0.2.0_linux_amd64.tar.gz
worrelld-t2 version
```

## 4. Node'u başlat (init)

> Daha önce kurulum yaptıysanız `priv_validator_key.json` dosyanızı silmeyin.

```bash
worrelld-t2 init $MONIKER --chain-id worrell-testnet-2 --default-denom uworrell --home $T2_HOME
worrelld-t2 config set client chain-id worrell-testnet-2 --home $T2_HOME
worrelld-t2 config set client keyring-backend test --home $T2_HOME
worrelld-t2 config set client node tcp://127.0.0.1:47657 --home $T2_HOME
```

## 5. Genesis indir

```bash
curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/genesis.json -o $T2_HOME/config/genesis.json
echo "ed4555669ba42158ee97a59d9f4b527f8491833848a3e2440d38d127f89a018a  $T2_HOME/config/genesis.json" | sha256sum -c -
```

`OK` görmeden devam etmeyin.

## 6. Portları ayarla

Önce portların boş olduğunu kontrol edin:

```bash
for p in 47656 47657 47658 47660 47060 47317 47090; do echo -n "$p: "; ss -ltn | grep -q ":$p " && echo DOLU || echo BOS; done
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

## 7. Peer ve gas ayarları

```bash
PEERS=$(curl -s https://raw.githubusercontent.com/worrellchain/networks/main/worrell-testnet-2/peers.txt | paste -sd, -)
sed -i "s|^persistent_peers = .*|persistent_peers = \"$PEERS\"|" $T2_HOME/config/config.toml
sed -i 's|^minimum-gas-prices = .*|minimum-gas-prices = "0.025uworrell"|' $T2_HOME/config/app.toml
```

## 8. Pruning ve indexer

```bash
sed -i \
  -e 's|^pruning = .*|pruning = "custom"|' \
  -e 's|^pruning-keep-recent = .*|pruning-keep-recent = "100"|' \
  -e 's|^pruning-interval = .*|pruning-interval = "20"|' $T2_HOME/config/app.toml
sed -i 's|^indexer = .*|indexer = "null"|' $T2_HOME/config/config.toml
```

## 9. systemd servisi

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

## 10. State sync (önerilen)

Yalnızca **yeni** node için. İki hash **aynı** olmalı:

```bash
RPC1=https://worrell-rpc-t2.crptcpchk.com
RPC2=https://worrell-testnet2-rpc.bonynode.online
LATEST=$(curl -s $RPC1/block | jq -r .result.block.header.height)
HEIGHT=$(( (LATEST - 2000) / 1000 * 1000 ))
HASH=$(curl -s "$RPC1/block?height=$HEIGHT" | jq -r .result.block_id.hash)
HASH2=$(curl -s "$RPC2/block?height=$HEIGHT" | jq -r .result.block_id.hash)
echo "$HEIGHT"; echo "$HASH"; echo "$HASH2"
```

Aynıysa:

```bash
sed -i "/^\[statesync\]/,/^\[blocksync\]/ {
  s|^enable = .*|enable = true|
  s|^rpc_servers = .*|rpc_servers = \"$RPC1,$RPC2\"|
  s|^trust_height = .*|trust_height = $HEIGHT|
  s|^trust_hash = .*|trust_hash = \"$HASH\"|
}" $T2_HOME/config/config.toml
```

Node daha önce çalıştıysa (logda `Found local state with non-zero height, skipping state sync`) zincir verisini sıfırlayın. Anahtarlar ve ayarlar korunur:

```bash
sudo systemctl stop worrelld-t2
cp $T2_HOME/data/priv_validator_state.json $HOME/t2_state.backup
worrelld-t2 comet unsafe-reset-all --keep-addr-book --home $T2_HOME
cp $HOME/t2_state.backup $T2_HOME/data/priv_validator_state.json
```

State sync istemiyorsanız bu adımı atlayın, node genesis'ten senkronlanır.

## 11. Başlat ve logları izle

```bash
sudo systemctl restart worrelld-t2
sudo journalctl -u worrelld-t2 -f -o cat
```

Logdan `Ctrl+C` ile çıkılır, node çalışmaya devam eder. Senkron durumu:

```bash
worrelld-t2 status --home $T2_HOME | jq '.sync_info | {latest_block_height, catching_up}'
```

`catching_up: false` olmadan validator oluşturmayın.

## 12. Cüzdan

Yeni cüzdan:

```bash
worrelld-t2 keys add validator-key --home $T2_HOME
```

Mevcut cüzdanı içe aktarma:

```bash
worrelld-t2 keys add validator-key --recover --home $T2_HOME
```

```bash
worrelld-t2 keys show validator-key -a --home $T2_HOME
```

Mnemonic'i yalnızca komutun sorduğu alana yazın. `test` keyring şifresizdir, sadece testnet içindir.

## 13. Token al

**Faucet şu an kapalı.** Açıldığında (istek başına 100 WORRELL):

```bash
curl -X POST http://144.91.82.147:4500 -H 'Content-Type: application/json' -d "{\"address\":\"$(worrelld-t2 keys show validator-key -a --home $T2_HOME)\"}"
```

```bash
worrelld-t2 query bank balances $(worrelld-t2 keys show validator-key -a --home $T2_HOME) --home $T2_HOME
```

## 14. Validator oluştur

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

`BOND_STATUS_BONDED` görmelisiniz.

## 15. Ek delegasyon

`<AMOUNT>` yerine miktarı yazın, fee için bir miktar bırakın.

```bash
worrelld-t2 tx staking delegate $(worrelld-t2 keys show validator-key --bech val -a --home $T2_HOME) <AMOUNT>uworrell --from validator-key --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell --home $T2_HOME
```

## 16. İzleme ve unjail

```bash
worrelld-t2 query slashing signing-info $(worrelld-t2 comet show-address --home $T2_HOME) --home $T2_HOME
```

Jail olursa (en az 12 saat sonra):

```bash
worrelld-t2 tx slashing unjail --from validator-key --gas auto --gas-adjustment 1.5 --gas-prices 0.025uworrell --home $T2_HOME
```

## 17. Anahtar yedeği

```bash
mkdir -p $HOME/key-backup-t2 && cp $T2_HOME/config/priv_validator_key.json $HOME/key-backup-t2/
```

Yedeği ayrıca sunucu dışında güvenli bir yerde saklayın.

## Güvenlik notları

- `priv_validator_key.json`, `node_key.json` ve mnemonic'i asla paylaşmayın veya repoya eklemeyin.
- Aynı consensus anahtarını iki node'da çalıştırmayın (double sign, %5 slash).
