---
description: Overview of the rotki dashboard showing total balance, net value graph, balance breakdowns, and asset holdings.
---

# Dashboard

The dashboard is the first page you see after logging into rotki. It provides a high-level overview of your entire portfolio across all tracked accounts, exchanges, and manual balances.

![rotki Dashboard](/images/_shared/dashboard.webp)

## Progress Indicator

At the top of the dashboard, a progress indicator shows the status of ongoing operations such as balance queries, history event fetching, and historical balance processing. This bar appears automatically when rotki is working and can be dismissed.

## Total Balance

Your **Total Balance** is displayed in your configured [profit currency](/usage-guides/settings/general#profit-currency). This is the combined value of all your assets across every tracked source — blockchain accounts, exchange balances, and manual entries.

Below the total, a change indicator shows:

- A **green arrow up** with the percentage and absolute gain if your portfolio increased
- A **red arrow down** with the percentage and absolute loss if it decreased
- A **gray horizontal arrow** if there is no change

The change is calculated relative to the earliest snapshot in the selected timeframe.

## Net Value Graph

The graph visualizes your portfolio's total value over time, based on saved [balance snapshots](/usage-guides/portfolio/balances#balances-snapshots).

### Interacting with the Graph

- **Hover** over the graph to see the exact balance and date at any point
- **Click** on a snapshot point to open it in the [Snapshots manager](/usage-guides/statistics/snapshots)
- **Double-click** to reset the zoom level
- **Scroll wheel** to zoom in or out on the data
- **Drag** to pan across the timeline

### Timeframe Selection

Use the buttons above the graph to switch between timeframes:

- **1W** — Last week
- **2W** — Last 2 weeks
- **1M** — Last month [Premium]
- **3M** — Last 3 months [Premium]
- **1Y** — Last year [Premium]
- **All** — Full history since your first snapshot [Premium]

> [!NOTE]
> Free users can access the 1W and 2W timeframes. The longer timeframes (1M, 3M, 1Y, All) require a [premium subscription](/premium/).
> Timeframe buttons are also disabled if there are not enough snapshots to cover that period.

### Snapshot Controls

The snapshot dropdown button (next to the graph) shows when the last snapshot was taken and provides:

- **Force save** — Manually trigger a balance snapshot, ignoring any cache. Use it sparingly, as it may get you rate-limited by external services.
- **Ignore Errors** — A checkbox to save the snapshot even if some external service queries failed. The resulting snapshot may be incomplete. This setting persists across sessions.
- **Import Snapshot** — Upload previously exported snapshot CSV files (balance snapshot file + location data snapshot file). After import, rotki will log you out to apply the changes.

![The snapshot controls next to the net value graph](/images/usage-guides/portfolio/dashboard/snapshot_controls_menu.webp)

For browsing, editing, exporting, and deleting saved snapshots, see [Snapshots](/usage-guides/statistics/snapshots).

## Balance Summary

Below the graph, three columns break down your balances by source:

### Exchange Balances

Shows the total value held in each connected exchange. Click on an exchange name to navigate to its detailed balance view. If no exchanges are connected, an add button is shown to link one. To add an exchange connection, see [Exchange API Keys](/usage-guides/integrations/exchange-keys).

### Blockchain Balances

Lists each blockchain network where you have tracked accounts, with the total value per chain. Click on a chain name to view the accounts on that specific network.

The refresh button on this card has a dropdown with two options:

- **Only Refresh Balances** — Re-queries balances for all tracked addresses (default)
- **Redetect Tokens** — Also scans for newly acquired tokens before refreshing balances

To add blockchain accounts, see [Accounts](/usage-guides/portfolio/accounts).

### Manual Balances

Displays manually tracked balances grouped by location (e.g., External, Blockchain, specific exchanges). These are useful for tracking assets that rotki can't query automatically, such as real estate, stocks, or assets on unsupported chains. See [Manual Balances](/usage-guides/portfolio/balances#manual-balances) for how to add them.

## Assets Table

![Dashboard Assets Table](/images/usage-guides/portfolio/dashboard/assets.webp)

The assets table shows all your holdings aggregated across all sources. Each row displays:

| Column             | Description                                                          |
| ------------------ | -------------------------------------------------------------------- |
| **Asset**          | The asset name, symbol, and the chain it's on (for tokens)           |
| **Location**       | Icons showing where the asset is held (blockchain, exchange, manual) |
| **Price**          | Current price in your profit currency                                |
| **Amount**         | Total quantity you hold                                              |
| **Value**          | Total value in your profit currency                                  |
| **% of Net Value** | What percentage of your total portfolio this asset represents        |

### Table Features

- **Sorting** — Click any column header to sort. Default sort is by value (descending).
- **Search** — Use the search box to filter by asset name, symbol, or **contract address**. Pasting a contract address is the quickest way to pin down a token whose name you do not know, or one that shares a symbol with several others. An asset whose symbol or name is exactly what you typed is shown first, so searching for `eth` finds ETH rather than burying it under every token containing those letters. Matches appear as you type.
- **Pagination** — Configure how many rows to display per page using the "Rows per page" dropdown.
- **Column Visibility** — Click the column configuration button to toggle optional columns ("% of Net Value" and "% of Group").
- **Row Expansion** — Click the expand arrow on a row to see a detailed breakdown of where that asset is held (per chain, per exchange, per protocol).
- **Total Row** — A summary row at the bottom shows the aggregate value of all displayed assets.

> [!TIP]
> If an asset shows a warning icon, it means the asset is not recognized by rotki's asset database. You can click the warning to navigate to the manual balance page for that asset.

### Uniswap V3 positions

In the **Assets** table, search for `UNI-V3-POS-` followed by the position ID. For example, to find position #1234, enter `UNI-V3-POS-1234`.

If the position is missing, [search for it on the account that holds it](/usage-guides/portfolio/accounts#find-uniswap-v3-positions). If rotki finds it but the table still doesn't show it, check [Hide small balances](/usage-guides/portfolio/balances#hide-small-balances). This filter hides positions at or below the threshold, including positions that don't have a price yet.

The estimated value includes your active liquidity, uncollected fees and any tokens you withdrew from the pool but have yet to collect. If you remove all liquidity but haven't collected the tokens yet, the position can still have value.

If rotki can't read the latest fee data, the estimate may omit newly earned fees. Refresh the account's balances to try again.

After you collect, refresh your balances. The position's value no longer includes the collected tokens. If you track the receiving wallet, you'll see the tokens there.

## Liquidity Pools

If you hold Uniswap V2 or SushiSwap pool tokens, the **Liquidity Pools** table below the assets table shows these details for each pool.

- Pool name with icons for the constituent assets
- Total value of your position
- Percentage of net value

Click the expand arrow to see the detailed asset composition of each pool.

> [!NOTE]
> Some liquidity pool details are only available with a [premium subscription](/premium/). These are indicated by a lock icon.

## Liabilities

If you have any tracked liabilities (debts), a **Liabilities** table appears with the same structure as the assets table, showing your outstanding obligations.

## NFT Balances

If the NFT module is enabled, the **NFT Balances** table shows NFTs owned by your tracked accounts:

- NFT name and collection
- Price in the NFT's native asset
- Estimated value in your profit currency
- Percentage of your net value

Click the link icon to navigate to the full [NFT balances](/usage-guides/portfolio/balances#nfts) page for more details on managing NFT prices and display settings.

## Refreshing Data

Click **Refresh Prices** below the balance summary to update all asset prices from the configured [price oracles](/usage-guides/settings/blockchain#price-oracle-settings).

To refresh balances from specific sources, use the refresh button on the individual balance summary columns (Exchange, Blockchain, or Manual).
