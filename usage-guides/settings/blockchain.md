---
description: Configure rotki's chain-related settings, including query exclusions, account activity detection, transaction indexers, price oracles, RPC nodes, and which DeFi modules are enabled.
---

# Chains, Oracles, RPC & Modules

In the app these are four separate settings pages: **Chains**, **Oracles**, **RPC Nodes**, and **Modules**. They are documented together here because they all control how rotki queries blockchains and prices.

## Chain queries & detection

![The Chains settings page](/images/usage-guides/settings/blockchain/chains.webp)

### Skip chains and addresses

Use **Skip chains and addresses** to reduce work when you track addresses across many chains but do not need rotki to query every combination.

Add either of these rules:

- **Chain**: Skip every tracked address on the selected chain.
- **Address**: Skip a selected address on one or more selected chains.

Skipped chains and addresses are excluded from future balance, transaction, token-detection, and history-event queries. Anything skipped is treated as not tracked, so its balances stop appearing in rotki even though they are still cached: the balances that have already been saved are filtered out of the response, not deleted from your database. Remove the rule and they come back. History events already stored are kept and remain visible. The setting also does not affect cross-chain account activity detection for newly added addresses.

Use it to avoid unnecessary queries and improve performance when several chains are tracked. Remove a rule at any time to include that chain or address in future queries again.

### Skip account activity detection

Configure which EVM chains should not be considered when rotki checks a tracked address for activity on other chains. This prevents the address from being added automatically to those chains; it does not stop querying chains that are already tracked. Use **Skip chains and addresses** above to stop existing query work.

## EVM

### Treat ETH2 as ETH

If enabled, ETH2 (staked ETH) will appear as ETH in the UI, and all tables and charts will combine the values of ETH and ETH2.

## Indexers

rotki uses indexers to find transactions for your tracked addresses and to check for activity when adding an address across EVM chains. In **Settings → Chains → Indexer Order**, you can change the default order or choose an order for a specific chain. If one indexer fails, rotki tries the next one in the list.

By default, Base, Optimism and Gnosis list Blockscout first. If rotki detects a paid Etherscan key, it tries Etherscan first on these chains unless you have changed their order.

### API keys and chain coverage

You only need one of the listed options per chain. Add your keys under [API Keys → External Services](/usage-guides/integrations/external-services#etherscan). Each provider uses a single key across the chains your plan covers.

| Chain                                       | Options for transaction history                                |
| ------------------------------------------- | -------------------------------------------------------------- |
| Ethereum                                    | Routescan without a key, or a free Etherscan or Blockscout key |
| Arbitrum One, Polygon PoS                   | Free Etherscan or Blockscout key                               |
| Base                                        | Paid Blockscout or paid Etherscan plan                         |
| Binance Smart Chain, Hyperliquid (HyperEVM) | Paid Etherscan plan                                            |
| Gnosis, Optimism                            | Free Blockscout key or paid Etherscan plan                     |
| Monad                                       | Free Etherscan key                                             |
| Scroll                                      | Free Blockscout key                                            |

- **Base** requires a paid plan from either provider, even if rotki suggests a free Blockscout key. If your key works on another chain but fails on Base, check your plan before replacing the key.
- On **Hyperliquid**, Core balances can appear even if HyperEVM history fails to sync. You may still see Blockscout in the Hyperliquid indexer list. Its public Hyperscan endpoint has been discontinued.
- **Optimism** history from Blockscout may be incomplete before the Bedrock upgrade.

Provider coverage can change. Check [Etherscan's supported chains](https://docs.etherscan.io/supported-chains) and [Blockscout's plan restrictions](https://docs.blockscout.com/rate-limits) before subscribing.

### When balances appear but transactions are missing

rotki can read balances from an RPC node even when an indexer cannot fetch your transaction history. On Base, for example, you can [find Uniswap V3 positions your account holds directly](/usage-guides/portfolio/accounts#find-uniswap-v3-positions) without a paid indexer plan. The search won't fill gaps in your transaction history.

If you know which transaction is missing, [add it by hash](/usage-guides/history/events#add-transaction-by-hash) and refresh the chain's balances. Check the decoded events for missing internal transfers before matching movements or bridges.

### Suppressing indexer notifications

When a chain has no usable indexer, rotki raises a **"No indexers available"** notification for it.
If it names a chain you have no intention of configuring, the notification offers to suppress it:
confirm, and rotki stops raising it for that chain.

Suppressed chains are listed under **Suppressed "No indexers available" notifications** on this page.
Remove a chain from that list to start showing its notification again.

![Suppressed indexer notifications](/images/usage-guides/settings/blockchain/indexer_notifications.webp)

Suppression is per chain, so silencing one never silences another. Even without suppressing anything,
a notification you keep ignoring backs off on its own — see
[how often a notification repeats](/usage-guides/utilities/#how-often-a-notification-repeats).

### Recommended settings after upgrading

Some releases change which indexer a chain should use by default. When that happens and you had
already chosen your own order for the affected chain, rotki shows a recommended-settings dialog after
the upgrade rather than silently overriding your choice.

Upgrading to 1.44 shows this for **Gnosis** if you have Gnosis events and had picked your own order.
It explains that Etherscan no longer serves Gnosis for free, shows which of the two keys you already
have, and preselects the order matching them. You can accept the recommendation or keep what you had.

## Price Oracle Settings

![Change the order of price sources](/images/usage-guides/settings/blockchain/price_oracle_order.webp)

Here, you can customize the order in which price oracles are queried, both for current and historical prices. This determines which price source to check first, second, and so on.

Both lists offer CryptoCompare, CoinGecko, DefiLlama, Alchemy, Moralis, Uniswap V2 and Uniswap V3. Latest Prices additionally offers Kraken.

Manual prices are not part of this ordering. They always take precedence over any oracle, and you add them under [Managing prices](/usage-guides/data-management/prices).

DeFi oracles like Uniswap V2 and Uniswap V3 use only on-chain information to get current prices. This makes querying a bit slower, but it relies solely on the Ethereum chain. Prices for some assets may differ from Coingecko or CryptoCompare, depending on the conditions of the pools at the time of the query.

### Oracle cache

![Creating a historical price cache](/images/usage-guides/settings/blockchain/historical_price_cache.webp)

Querying historical prices from oracles such as CryptoCompare and CoinGecko is slow and can be slower due to rate limiting. rotki creates historical price caches during idle times.

Caches are managed outside the settings: open `Manage Prices` in the sidebar, then `Oracle Prices`, then its `Caches` tab. Request the creation of one by selecting the price oracle, the from asset of the pair and the to asset of the pair, then pressing `Create Cache`.

Manage existing historical price cache entries, inspect start and end dates, and delete caches if needed.

### Oracle Penalty Settings

Configure penalty behavior for misbehaving price oracles at runtime.

#### Oracle Penalty Duration

The duration in seconds for which an oracle is penalized after exceeding the failure threshold. Default is 1800 seconds (30 minutes).

#### Oracle Penalty Threshold Count

The number of consecutive failures after which an oracle is penalized and temporarily skipped. Default is 5.

## RPC Node Setting

This setting lets you change the nodes used to connect to blockchains. We give you a list of public nodes, but sometimes they are busy or down. The `Connectivity` column shows a `CONNECTED` or `FAILED` chip for each node, so you can see at a glance which ones are reachable.

It is good to add more nodes and set their priority. We always try your own nodes first, then use some random public nodes if needed. If you don't have your own node, we use public nodes.

The node's weight (percentage) shows how likely it is to be used. You can turn nodes on or off with the toggle button.

![Customizing the app's connection to EVM nodes](/images/usage-guides/settings/blockchain/nodes_management.webp)

In this menu you can also edit, delete or add more nodes.

![Add an EVM node](/images/usage-guides/settings/blockchain/nodes_management_addition.webp)

### Local Nodes

#### Connecting to a Kusama Client

rotki attempts to connect to a local Kusama node running on the default port `9933`. If no client is running, blockchain queries will use an external service.

#### Connecting to a Polkadot Client

Set the RPC endpoint for a Polkadot node here.

#### Connecting to an ETH Consensus Layer Beacon Node

Set the RPC endpoint for the Ethereum consensus layer beacon node. If unreachable, beaconcha.in will be used. For DAppNode Ethereum validator users, find the RPC node setting in the DAppNode Package for the Execution Client.

#### Connecting to a Bitcoin Mempool instance

A local Bitcoin node can be used to query balances and transactions via [Mempool](https://mempool.space)'s API. [Mempool](https://github.com/mempool/mempool) is an open source project that can be self-hosted on Bitcoin nodes. It is readily available to install on many full-node distros such as Umbrel or Raspiblitz. Mempool uses port 4080 by default. Please include this when setting the endpoint (e.g. `http://localhost:4080`). Other custom ports should also work.
Please note that transaction querying is currently not supported and historical transaction fetching will fail. Only address balance querying is supported when using a custom mempool instance.

## Module Settings

Choose the "Module" section of the settings to customize the enabled modules and the queried addresses for each module.

Enabling only the modules you use and specifying addresses improves querying speed.

![Managing module settings](/images/usage-guides/settings/blockchain/modules.webp)

### Activating/Deactivating Modules

View all modules in the table. Some are activated by default. Enable/disable a module by toggling the switch. Re-login for changes to take effect.

### Selecting Addresses

![Select address for modules](/images/usage-guides/settings/blockchain/modules_select_address.webp)

To limit querying to selected addresses, click the "edit/pencil" button on the module to select addresses. If no addresses are selected, rotki checks all eligible addresses, increasing query duration.
