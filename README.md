# Nexus SDK Tutorial - Part 1

This project demonstrates the Avail Nexus SDK for chain abstraction, allowing users to view unified balances across multiple blockchains.

## Features

- 🔗 **Unified Balance View** - See assets across all chains in one place
- 🔐 **Smart Wallet Integration** - Seamless connection with MetaMask and other wallets
- 🔄 **Real-time Updates** - Fresh balance data with refresh capabilities
- 🎨 **Professional UI** - Clean, responsive design with loading states
- ⚠️ **Error Resilient** - Graceful handling of network issues

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- MetaMask or another Web3 wallet
- Some testnet tokens (optional, for testing)

### Installation

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
Create a `.env.local` file and add your WalletConnect Project ID:
```
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your_project_id_here
```

Get your free WalletConnect Project ID from: https://cloud.walletconnect.com

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Supported Networks

This tutorial supports the following testnet networks:
- Sepolia (Ethereum testnet)
- Base Sepolia
- Polygon Amoy
- Arbitrum Sepolia
- Optimism Sepolia

## Project Structure

```
├── app/
│   ├── layout.tsx       # Root layout with providers
│   ├── page.tsx         # Main application page
│   └── globals.css      # Global styles
├── components/
│   ├── Web3Provider.tsx        # Wagmi & ConnectKit setup
│   ├── NexusProvider.tsx       # Nexus SDK initialization
│   ├── WalletConnection.tsx    # Wallet connection UI
│   └── UnifiedBalances.tsx     # Balance display component
└── docs-part1.md        # Tutorial documentation
```

## Learn More

- [Avail Nexus SDK Documentation](https://docs.availproject.org)
- [Tutorial Blog Post](https://blog.availproject.org/avail-nexus-sdk-tutorial-part-1-setup-and-balances/)
- [Next.js Documentation](https://nextjs.org/docs)
- [ConnectKit Documentation](https://docs.family.co/connectkit)

## Troubleshooting

### SDK Won't Initialize
- Ensure MetaMask is unlocked and connected
- Check browser console for specific error messages
- Try refreshing the page after wallet connection

### No Balances Showing
- Make sure you have assets on supported testnet networks
- Try the refresh button to fetch latest data
- Check that your wallet has permissions for the connected networks

## Next Steps

This is Part 1 of the tutorial series. Stay tuned for:
- **Part 2**: Token Approvals and Swaps
- **Part 3**: Cross-Chain Transactions
- **Part 4**: Production Deployment

## License

MIT
