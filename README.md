# Survivalist dApp — Island of Ruin

The Survivalist dApp as a standalone top-level page, hosted here so a
wallet browser (MetaMask) can inject `window.ethereum` into the page
itself. The muse.ai share link serves the game inside a viewer frame,
which is why the Vault reported "window.ethereum: missing" even in the
MetaMask browser.

- `index.html` — the full dApp (v1): Island of Ruin survival game,
  wallet bar, 18-piece NFT Vault, $RUIN staking/market, Shop with 10
  packs, Sepolia testnet.
- Test mode only: Shop purchases use Sepolia test-ETH to the owner's
  public ETH payout wallet, or run as a labelled preview purchase
  without a wallet. On-chain minting still awaits contract deployment.
- No secrets in this repo. Do not commit API keys, passwords, tokens,
  wallet private keys, or seed phrases. The only wallet strings are
  public payout addresses.

## Test wallet connect

1. Paste this site's URL into MetaMask's Browser tab (fresh load).
2. Tap Connect Wallet and approve `eth_requestAccounts`.
3. The Vault should show your address instead of
   "window.ethereum: missing".
