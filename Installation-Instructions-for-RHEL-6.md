## Building from source

### Downloading dependencies
```shell
sudo yum install -y wget git libtool gmp-devel
sudo yum groupinstall -y "Development Tools"
```

### Installing Go 1.5
```shell
wget https://storage.googleapis.com/golang/go1.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.5.linux-amd64.tar.gz
echo "export PATH=$PATH:/usr/local/go/bin" | sudo tee -a /etc/profile && source /etc/profile
```

### Building Geth
```shell
git clone https://github.com/ethereum/go-ethereum.git
cd go-ethereum &&  make geth
```

You can now run `build/bin/geth` to start your node.

After installing, run `geth account new` to create an account on your node.

You should now be able to run `geth` and connect to the network.

Make sure to check the different options and commands with `geth --help`

You can alternatively install only the `geth` CLI with `apt-get install geth` if you don't want to install the other utilities (`bootnode`, `evm`, `disasm`, `rlpdump`, `ethtest`).
