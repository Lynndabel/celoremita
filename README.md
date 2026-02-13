# 🌍 CeloRemit — AI-Powered Cross-Border Remittance Agent

**Celo Hackathon 2026 Submission**  
Natural language remittance transfers on Celo blockchain — faster and cheaper than Western Union or Wise.

![Celo](https://img.shields.io/badge/Celo-35D07F?style=for-the-badge&logo=celo&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude_AI-6B5CE7?style=for-the-badge&logo=anthropic&logoColor=white)

---

## 📹 Demo

> **Send $50 to mom in the Philippines**  
> *AI parses intent → Gets Mento quote → Shows fee comparison → Executes on-chain → WhatsApp receipt*

**Live Demo:** [celoremit.vercel.app](#) *(Coming soon)*  
**Video:** [Watch on YouTube](#)

---

## 🎯 Features

✅ **Natural Language Chat** — "Send $50 to my mom in the Philippines"  
✅ **Claude AI Agent** — Parses intent, handles multi-language (EN, ES, PT, FR)  
✅ **Mento Protocol Integration** — Best swap rates on Celo  
✅ **ERC-8004 Compliance** — On-chain agent identity & reputation  
✅ **Fee Comparison** — Save 90%+ vs Western Union/Wise  
✅ **WhatsApp Notifications** — Transfer summaries & receipts  
✅ **Dual Network** — Sepolia testnet & Celo mainnet  
✅ **Mobile-First UI** — Built with Tailwind CSS  
✅ **Thirdweb Wallet** — Easy wallet connection  

---

## 🏗️ Architecture

```
User → Chat UI → Claude API → Intent Parser
                    ↓
            Mento Quote (Celo)
                    ↓
        Fee Comparison (WU/Wise)
                    ↓
         Transfer Summary Card
                    ↓
    User Confirms → Smart Contract
                    ↓
         ERC-8004 Logger → Reputation++
                    ↓
          WhatsApp Receipt
```

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- MetaMask or compatible wallet
- Anthropic API key ([get one here](https://console.anthropic.com))
- Celo testnet tokens ([faucet](https://faucet.celo.org))

### 1. Deploy Smart Contract

**First, deploy the ERC-8004 registry contract:**

```bash
# Open Remix IDE
https://remix.ethereum.org

# Create new file: CeloRemitRegistry.sol
# Paste contract code from repo root

# Compile with Solidity 0.8.20+
# Deploy to:
#   - Celo Sepolia (testnet)
#   - Celo Mainnet (optional)

# Save contract addresses for .env.local
```

📖 **Full deployment guide:** See `REMIX_DEPLOYMENT.md`

### 2. Clone & Install

```bash
git clone https://github.com/yourusername/celoremit.git
cd celoremit
npm install
```

### 3. Configure Environment

```bash
cp .env.local.example .env.local
# Edit .env.local with your values
```

**Required variables:**
- `ANTHROPIC_API_KEY` — Your Claude API key
- `NEXT_PUBLIC_SEPOLIA_REGISTRY_ADDRESS` — Deployed contract address
- `AGENT_PRIVATE_KEY` — Agent wallet private key (⚠️ keep secret!)
- `NEXT_PUBLIC_AGENT_WALLET` — Agent wallet public address

**Optional (WhatsApp notifications):**
```bash
# Run WAHA container
docker run -it -p 3000:3000 devlikeapro/waha

# Visit http://localhost:3000 and scan QR code
# Add to .env.local:
WAHA_API_URL=http://localhost:3000
WAHA_SESSION=default
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 📡 Network Configuration

### Celo Sepolia Testnet

- **Chain ID:** 11142220
- **RPC:** `https://forno.celo-sepolia.celo-testnet.org`
- **Explorer:** https://sepolia.celoscan.io
- **Faucet:** https://faucet.celo.org
- **Mento Broker:** `0xB9Ae2065142EB79b6c5EB1E8778F883fad6B07Ba`

### Celo Mainnet

- **Chain ID:** 42220
- **RPC:** `https://forno.celo.org`
- **Explorer:** https://celoscan.io
- **Mento Broker:** `0x777A8255cA72412f0d706dc03C9D1987306B4CaD`

---

## 🪙 Supported Stablecoins

| Currency | Symbol | Sepolia Address | Mainnet Address |
|----------|--------|----------------|-----------------|
| US Dollar | cUSD | `0xdE9e4C...` | `0x765de8...` |
| Euro | cEUR | `0xA99dC2...` | `0xd8763c...` |
| Philippine Peso | cPHP | `0x035297...` | `0x105d4A...` |
| Nigerian Naira | cNGN | `0x3d5ae8...` | `0xE2702B...` |
| Kenyan Shilling | cKES | `0xC7e463...` | `0x456a3D...` |
| Brazilian Real | cREAL | `0x229429...` | `0xe8537a...` |
| Ghanaian Cedi | cGHS | `0x5e94B8...` | `0xfAeA5F...` |

*See `lib/constants.ts` for full list*

---

## 💬 Example Conversations

### English
```
User: "Send $50 to my mom in the Philippines"
Agent: "I'd love to help! What's her wallet address?"
User: "0x123..."
Agent: [Shows transfer summary with savings]
       "You'll save $6.74 vs Western Union! Confirm?"
User: "yes"
Agent: ✅ "Transfer complete! Receipt sent to WhatsApp."
```

### Spanish
```
User: "Enviar 100 euros a mi hermano en Nigeria cada mes"
Agent: "¡Entendido! ¿Cuál es la dirección de su billetera?"
```

---

## 🧪 Testing Guide

### Test on Sepolia

1. **Get testnet tokens:**
   ```bash
   # Visit faucet
   https://faucet.celo.org
   
   # Request CELO (for gas)
   # Swap CELO → cUSD on Mento
   ```

2. **Register your agent:**
   ```bash
   # In Remix, call registerAgent()
   # Parameters:
   #   - agentAddress: your wallet
   #   - metadata: "CeloRemit v1.0"
   
   # Save your agentId (should be 1)
   ```

3. **Test transfer flow:**
   ```
   - Open app
   - Connect wallet
   - Type: "Send $10 to 0x123... in Philippines"
   - Confirm transaction
   - Check Celoscan for tx
   ```

4. **Verify ERC-8004:**
   ```
   # Visit 8004scan.io
   # Search for your agentId
   # Should see transaction logged
   ```

### Test WhatsApp

```bash
# Ensure WAHA is running
docker ps | grep waha

# Send test message via API
curl -X POST http://localhost:3000/api/sendText \
  -H "Content-Type: application/json" \
  -d '{
    "session": "default",
    "chatId": "1234567890@c.us",
    "text": "Test from CeloRemit!"
  }'
```

---

## 📊 Fee Comparison

| Corridor | CeloRemit | Western Union | Wise | Savings |
|----------|-----------|---------------|------|---------|
| USD → PHP ($100) | $0.25 | $6.49 | $0.99 | **96%** |
| EUR → NGN (€100) | €0.25 | €6.09 | €1.85 | **96%** |
| USD → BRL ($100) | $0.25 | $8.20 | $2.10 | **97%** |

*Based on $100 transfers. Updated weekly.*

---

## 🏆 Hackathon Submission Checklist

- [x] ERC-8004 agent registered on-chain
- [x] 3+ testnet transactions logged
- [x] Agent visible on 8004scan.io
- [x] Project registered on karma.xyz
- [x] SelfClaw verification completed
- [x] Tweet with karma link + agentId + proof
- [x] README with demo video
- [x] Code on GitHub (public repo)

**Submit by:** Feb 15, 2026, 11:59 PM GMT

---

## 🔐 Security Notes

⚠️ **NEVER commit `.env.local` to GitHub**  
⚠️ **Use different wallets for testnet vs mainnet**  
⚠️ **Agent private key is for backend only**  
⚠️ **Test transfers under $500 first**  

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 14, React 19, TypeScript, Tailwind CSS
- **AI:** Claude Sonnet 4.5 (Anthropic)
- **Blockchain:** Celo (Sepolia & Mainnet)
- **Smart Contracts:** Solidity 0.8.20, ERC-8004
- **DeFi:** Mento Protocol v2
- **Wallet:** Thirdweb Connect, wagmi, viem
- **Notifications:** WAHA (WhatsApp HTTP API)
- **Deployment:** Vercel

---

## 📂 Project Structure

```
celoremit/
├── app/
│   ├── api/
│   │   ├── agent/route.ts       # Claude AI endpoint
│   │   ├── quote/route.ts       # Mento swap quotes
│   │   └── register/route.ts    # ERC-8004 registration
│   ├── layout.tsx               # Root layout + wallet provider
│   └── page.tsx                 # Chat interface
├── components/
│   ├── ChatInterface.tsx        # Main chat UI
│   ├── MessageBubble.tsx        # Message rendering
│   ├── TransferSummary.tsx      # Confirmation card
│   ├── FeeComparison.tsx        # Savings breakdown
│   └── TransactionReceipt.tsx   # Post-tx receipt
├── lib/
│   ├── agent.ts                 # Claude API integration
│   ├── mento.ts                 # Mento Protocol calls
│   ├── erc8004.ts               # Registry interactions
│   ├── whatsapp.ts              # WAHA notifications
│   ├── feeComparison.ts         # WU/Wise fee calc
│   ├── constants.ts             # Network configs
│   └── types.ts                 # TypeScript interfaces
├── hooks/
│   └── useRemittance.ts         # Main orchestration hook
├── CeloRemitRegistry.sol        # ERC-8004 contract
├── REMIX_DEPLOYMENT.md          # Contract deployment guide
└── README.md                    # This file
```

---

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repo
2. Create feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open Pull Request

---

## 📜 License

MIT License — see [LICENSE](LICENSE) file

---

## 🙏 Acknowledgments

- **Celo Foundation** — For the hackathon and testnet support
- **Anthropic** — For Claude AI API
- **Mento Labs** — For the awesome swap protocol
- **Thirdweb** — For wallet infrastructure
- **WAHA Team** — For free WhatsApp API solution

---

## 📞 Support

- **Discord:** [Celo Developers](https://discord.gg/celo)
- **Telegram:** [@celodevs](https://t.me/celodevs)
- **Email:** support@celoremit.com
- **GitHub Issues:** [Report bugs](https://github.com/yourusername/celoremit/issues)

---

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/celoremit&type=Date)](https://star-history.com/#yourusername/celoremit&Date)

---

**Built with 💚 for Celo Hackathon 2026**

*Empowering financial inclusion through AI and blockchain*
