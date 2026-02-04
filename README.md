# Zunes-wallet
A crypto wallet for Ethereum.

## Features
- Connect MetaMask or any EVM-compatible wallet
- Display wallet address, network, and balance
- Resolve ENS name when available
- Portfolio value in USD and live ETH price
- Gas price monitoring
- Send ETH with an optional memo and Max helper
- Receive QR code and copy-to-clipboard
- Network switching and explorer shortcuts
- Recent transactions with token transfers (ERC-20)
- Token balance tracking (ERC-20 via explorer API)
- Activity feed for session events

## Run locally
Open [index.html](index.html) in a browser with a wallet extension installed.

## Notes
- This is a client-side demo and does not store private keys.
- Transactions are signed by the connected wallet.
- ETH price comes from the public CoinGecko API.
