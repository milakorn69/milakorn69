<p align="center">
  <a href="https://mrs-ml.website"><img src="https://raw.githubusercontent.com/milakorn69/profile-assets/main/ml_banner.png" alt="MrsML · Validator and Lava Network RPC provider"></a>
</p>

<p align="center">
  Independent validator and RPC provider on the <b>Lava Network</b> since 2023.<br>
  Dedicated nodes from Ethereum and Starknet to NEAR, Cosmos and Bitcoin, mainnet and testnet.
</p>

<p align="center">
  <a href="https://mrs-ml.website"><b>mrs-ml.website</b></a>
  &nbsp;·&nbsp; <a href="https://mrs-ml.website/#delegate">Delegate</a>
  &nbsp;·&nbsp; <a href="https://info.lavanet.xyz/provider/lava@1gvwswcf0u3hfuxvlsvq88r90587t7snk20q0w3">Lava Info</a>
  &nbsp;·&nbsp; <a href="https://twitter.com/milakorn69">X</a>
</p>

<br>

<a href="https://mrs-ml.website/#networks"><img src="media/status.svg" alt="Live status of MrsML's Lava services: relays, health and networks" width="100%"></a>

<sub>The card above is redrawn every 12 hours from the same data the website uses. Nothing on it is typed by hand.</sub>

## Tools

<p align="center">
  <a href="https://github.com/milakorn69/release-watch"><img src="media/tools/badge-release-watch.svg" width="48" alt="release-watch"></a>
  <a href="https://github.com/milakorn69/lava-stake-watch"><img src="media/tools/badge-lava-stake-watch.svg" width="48" alt="lava-stake-watch"></a>
  <a href="https://github.com/milakorn69/cosmovisor-prep"><img src="media/tools/badge-cosmovisor-prep.svg" width="48" alt="cosmovisor-prep"></a>
  <a href="https://mrs-ml.website"><img src="media/tools/badge-mrs-ml-website.svg" width="48" alt="mrs-ml.website"></a>
</p>

<p align="center"><sub>Watch · Guard · Prepare · Serve</sub></p>

Small, single-purpose tools I run for my own infrastructure and publish as they are.

<p align="center">
  <a href="https://github.com/milakorn69/release-watch"><img src="media/tools/release-watch.svg" width="49%" alt="release-watch: node releases and on-chain upgrade plans, flagged in Telegram before the upgrade height"></a>
  <a href="https://github.com/milakorn69/lava-stake-watch"><img src="media/tools/lava-stake-watch.svg" width="49%" alt="lava-stake-watch: frozen and jailed chains, endpoints, delegations and a daily rewards report for a Lava provider"></a>
  <a href="https://github.com/milakorn69/cosmovisor-prep"><img src="media/tools/cosmovisor-prep.svg" width="49%" alt="cosmovisor-prep: the next Cosmos SDK upgrade binary in place and checked before the height, without running it"></a>
  <a href="https://mrs-ml.website"><img src="media/tools/mrs-ml-website.svg" width="49%" alt="mrs-ml.website: live relays, health and networks of the MrsML provider, and how to delegate LAVA"></a>
</p>


## Delegate LAVA

Delegations go to the provider address below. Rewards follow the RPC traffic the provider serves, so the card above is the best picture of what a delegation earns from.

```text
lava@1gvwswcf0u3hfuxvlsvq88r90587t7snk20q0w3
```

Step-by-step instructions are on [mrs-ml.website/#delegate](https://mrs-ml.website/#delegate).

## How it runs

Servers in Germany, running Debian with Proxmox, LXC containers and Docker. Prometheus and Grafana watch the nodes around the clock, alerts go to Telegram, and release-watch flags upgrades before they land.


