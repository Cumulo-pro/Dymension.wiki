<h3>🛠 Manual installation</h3>

<h4>Updating packages and installing dependencies</h4>
<pre>sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git jq lz4 build-essential unzip</pre>

<h4>Install go (>=1.18.)</h4>
<pre>cd $HOME
VER="1.19.1"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm -rf  "go$VER.linux-amd64.tar.gz"
echo "export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
go version</pre>

<h4>Download and compile binaries</h4>
<pre>cd $HOME
rm -rf <?php echo $chain ?> 
git clone https://github.com/dymensionxyz/dymension.git --branch v0.2.0-beta
cd <?php echo $chain ?>/
make install

</pre>
<pre>
dymd version --long | head
* version: v0.2.0-beta
* commit: 987e33407911c0578251f3ace95d2382be7e661d
</pre>

<h4>Configure and start the application</h4>
<pre>
<?php echo $chaind ?> config keyring-backend test 
<?php echo $chaind ?> config chain-id <?php echo $chain_id ?> </pre>

<h4>Download genesis</h4>
<pre>
wget -O genesis.json https://raw.githubusercontent.com/dymensionxyz/testnets/main/dymension-hub/35-C/genesis.json -O $HOME/.<?php echo $chain ?>/config/genesis.json
</pre>

<h4>Set seeds</h4>

<pre>
sed -i 's/seeds = ""/seeds = "c6cdcc7f8e1a33f864956a8201c304741411f219@3.214.163.125:26656"/' ~/.dymension/config/config.toml
</pre>

<h4>Configure pruning</h4>
<pre>
PRUNING="custom"
PRUNING_KEEP_RECENT="100"
PRUNING_INTERVAL="10"
 
sed -i -e "s/^pruning *=.*/pruning = \"$PRUNING\"/" $HOME/.<?php echo $chain ?>/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \
\"$PRUNING_KEEP_RECENT\"/" $HOME/.<?php echo $chain ?>/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \
\"$PRUNING_INTERVAL\"/" $HOME/.<?php echo $chain ?>/config/app.toml</pre>

<h4>Set the minimum gas price</h4>
<pre>sed -i -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"0utia\"/" $HOME/.<?php echo $chain ?>/config/app.toml

sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.<?php echo $chain ?>/config/config.toml</pre>

<h4>Activate prometheus<h4>
<pre>sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.<?php echo $chain ?>/config/config.toml</pre>

<h4>Clean up old data<h4>
<pre><?php echo $chaind ?> tendermint unsafe-reset-all --home $HOME/.<?php echo $chain ?> --keep-addr-book</pre>

 
<h3>♻️ Fast synchronisation with snapshot (Optional)</h3>
<p>SOON</p>
<!--p>You can sync your <?php echo $name ?> node quickly by downloading a recent snapshot:</p>

<pre>cd $HOME
cp $HOME/.<?php echo $chain ?>/data/priv_validator_state.json $HOME/.<?php echo $chain ?>/priv_validator_state.json.backup
<?php echo $chaind ?> tendermint unsafe-reset-all --home $HOME/.<?php echo $chain ?> --keep-addr-book

SNAP_NAME=$(curl -s https://snapshots4-testnet.nodejumper.io/humans-testnet/ | egrep -o ">testnet-1.*\.tar.lz4" | tr -d ">")
curl https://snapshots4-testnet.nodejumper.io/humans-testnet/${SNAP_NAME} | lz4 -dc - | tar -xf - -C $HOME/.<?php echo $chain ?>

mv $HOME/.<?php echo $chain ?>/priv_validator_state.json.backup $HOME/.<?php echo $chain ?>/data/priv_validator_state.json

   </pre-->

<h3>🛎 Service with SystemD</h3>
<p>Create the service file</p>
<pre>
sudo tee /etc/systemd/system/dymd.service > /dev/null &lt;&lt;EOF
[Unit]
Description=<?php echo $chaind ?> <?php echo $name ?> daemon
After=network-online.target
[Service]
User=$USER
ExecStart=$(which <?php echo $chaind ?>) start
Restart=on-failure
RestartSec=10
LimitNOFILE=10000
[Install]
WantedBy=multi-user.target
EOF
</pre>
 
<h4>Enable, start service and check logs</h4>
<pre>
sudo systemctl daemon-reload
sudo systemctl enable <?php echo $chaind ?>.service 
sudo systemctl restart <?php echo $chaind ?> 
sudo journalctl -u <?php echo $chaind ?> -f</pre>

<h3>🗝Wallet</h3>

<h4>Create wallet</h4>
<p>Don’t forget to save the mnemonic.</p>

<pre><?php echo $chaind ?> keys add <?php echo $wallet ?></pre>

<h4>Restore wallet</h4>
<pre><?php echo $chaind ?> keys add <?php echo $chain ?> --recover</pre>

<h4>Deposit funds into your wallet</h4>
<p>Before creating a validator, you have to deposit funds in your wallet, go to the Celestia discord server and request them in the faucet channel.</p>

<pre>$request address wallet</pre>

<h3>📝Validator</h3>


<h4>Create <?php echo $name ?> validator</h4>
<p>Before creating a validator, you should make sure that the node is synchronised and check the balance of your wallet.</p>

<h5>Check synchronisation status</h5>
<p>Once your node is fully synchronised, the output will read false.</p>

<pre><?php echo $chaind ?> status 2>&1 | jq .SyncInfo</pre>

<h5>Check your balance</h5>
<pre><?php echo $chaind ?> query bank balances $<?php echo $chain ?>_ADDRESS</pre>

<h5>Create validator</h5>
<pre><?php echo $chaind ?> tx staking create-validator \
  --amount 9000000uheart \
  --from <?php echo $wallet ?> \
  --commission-max-change-rate "0.01" \
  --commission-max-rate "0.2" \
  --commission-rate "0.05" \
  --min-self-delegation "1" \
  --pubkey  $(<?php echo $chaind ?> tendermint show-validator) \
  --moniker <?php echo $moniker ?> \
  --chain-id $<?php echo $chaind ?> \
  --gas auto \
  --gas-adjustment 1.3 \
  --fees 10000uheart</pre>

<p>You can add the flags — website — security-contact — identity — details (optional)</p>

<pre>--website <WEB_SITE_URL> \
--security-contact <YOUR_CONTACT> \
--identity <KEYBASE_IDENTITY> \
--details <YOUR_VALIDATOR_DETAILS></pre>

<h3>🎛 Monitoring</h3>
<p>If you want to set up a monitoring and alerting system use our guide to monitoring Cosmos nodes with tenderduty.</p>
<p>SOON</p>

<h3>🛎 SystemD commands</h3>
<h4>Stop the service</h4>
<pre>sudo systemctl stop <?php echo $chaind ?></pre>
<h4>Start service</h4>
<pre>sudo systemctl start <?php echo $chaind ?></pre>
<h4>Restart service</h4>
<pre>sudo systemctl restart <?php echo $chaind ?></pre>
<h4>Check logs</h4>
<pre>sudo journalctl -u <?php echo $chaind ?> -f</pre>
<h4>Check status</h4>
<pre>sudo systemctl status <?php echo $chaind ?></pre>

<h3>📈 Node information</h3>
<h4>Synchronization information</h4>
<pre><?php echo $chaind ?> status 2>&1 | jq .SyncInfo</pre>
<h4>Node information</h4>
<pre><?php echo $chaind ?> status 2>&1 | jq .NodeInfo</pre>
<h4>Validator information</h4>
<pre><?php echo $chaind ?> status 2>&1 | jq .ValidatorInfo</pre>
<h4>Get peers</h4>
<pre>echo $(<?php echo $chaind ?> tendermint show-node-id)'@'$(curl -s ifconfig.me)':'$(cat $HOME/.<?php echo $chaind ?>/config/config.toml | sed -n '/Address to listen for incoming connection/{n;p;}' | sed 's/.*://; s/".*//')</pre>

<h3>🔏 Wallet operation</h3>
<h4>Check balance</h4>
<pre><?php echo $chaind ?> query bank balances <?php echo $wallet ?>_ADDRESS</pre>
<h4>Wallet Key List</h4>
<pre><?php echo $chaind ?> keys list</pre>
<h4>Create a new wallet</h4>
<pre><?php echo $chaind ?> keys add <?php echo $wallet ?></pre>
<h4>Wallet recovering</h4>
<pre><?php echo $chaind ?> keys add <?php echo $wallet ?> --recover</pre>
<h4>Delete wallet</h4>
<pre><?php echo $chaind ?> keys delete <?php echo $wallet ?></pre>
<h4>Transfer funds</h4>
<pre><?php echo $chaind ?> tx bank send <?php echo $wallet ?>_ADDRESS <ANOTHER_<?php echo $wallet ?>_ADDRESS> 800000000udym --gas auto --gas-adjustment 1.3</pre>

<h3>💬 Governance</h3>
<h4>List all proposals</h4>
<pre><?php echo $chaind ?> query gov proposals</pre>
<h4>Vote YES</h4>
<pre><?php echo $chaind ?> tx gov vote 1 yes --from <?php echo $wallet ?> --chain-id <?php echo $chain_id ?> --gas-adjustment 1.4 --gas auto -y</pre>
<h4>Vote NO</h4>
<pre><?php echo $chaind ?> tx gov vote 1 no --from <?php echo $wallet ?> --chain-id <?php echo $chain_id ?> --gas-adjustment 1.4 --gas auto -y</pre>
<h4>Refrain</h4>
<pre><?php echo $chaind ?> tx gov vote 1 abstain --from <?php echo $wallet ?> --chain-id <?php echo $chain_id ?> --gas-adjustment 1.4 --gas auto -y</pre>

<h3>🚰 Staking, delegation and rewards</h3>
<h4>Withdraw all rewards</h4>
<pre><?php echo $chaind ?> tx distribution withdraw-all-rewards --from <?php echo $wallet ?> --chain-id $<?php echo $chain_id ?> --gas auto --gas-adjustment 1.3</pre>
<h4>Withdraw commission</h4>
<pre><?php echo $chaind ?> tx distribution withdraw-rewards $<?php echo $valoper ?> --from $<?php echo $wallet ?> --commission --fees 20udym</pre>
<h4>Delegate Stake</h4>
<pre><?php echo $chaind ?> tx staking delegate $<?php echo $valoper ?> 10000000utia --from $<?php echo $wallet ?> --chain-id $<?php echo $chain_id ?> --gas=auto --gas-adjustment 1.3</pre>

<h3>✔️ Validator operation</h3>
<h4>Edit validator</h4>
<pre><?php echo $chaind ?> tx staking edit-validator \
  --moniker=$NODENAME \
  --identity=<keybase_id> \
  --website="<website>" \
  --details="<validator_description>" \
  --chain-id=$<?php echo $chain_id ?> \
  --from=<?php echo $wallet ?> 
  --fees=200utia</pre>
  
<h3>Validator information</h3>
<pre><?php echo $chaind ?> status 2>&1 | jq .ValidatorInfo</pre>
<h4>Jailing information</h4>
<pre><?php echo $chaind ?> q slashing signing-info $(<?php echo $chaind ?> tendermint show-validator)</pre>
<h4>Validator unjailing</h4>
<pre><?php echo $chaind ?> tx slashing unjail --broadcast-mode=block --from <?php echo $wallet ?> --chain-id $<?php echo $chaind ?> --gas auto --gas-adjustment 1.5</pre>
 
<h3>🗑 Delete node</h3>
<pre>sudo systemctl stop <?php echo $chaind ?> 
sudo systemctl disable <?php echo $chaind ?> 
sudo rm -rf /etc/systemd/system/<?php echo $chaind ?>* 
sudo systemctl daemon-reload
sudo rm $(which <?php echo $chaind ?>) 
sudo rm -rf $HOME/.<?php echo $chaind ?> 
sudo rm -fr $HOME/<?php echo $chaind ?> 
</pre>
