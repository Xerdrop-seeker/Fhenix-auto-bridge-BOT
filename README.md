
# Fhenix Auto Bridge Bot 🌉

An automated bot for bridging ETH to Fhenix testnet with customizable daily transaction targets and smart gas management.

**GitHub Repository**: https://github.com/Xerdrop-seeker/Fhenix-auto-bridge-BOT

## 🚀 Features

- **Automated ETH Bridging**: Automatic deposits to Fhenix testnet
- **Smart Gas Management**: Dynamic gas price calculation with priority fees
- **Daily Transaction Quotas**: Configurable min/max transactions per day
- **Randomized Timing**: Variable delays between transactions
- **Progress Tracking**: Real-time progress bar with daily counters
- **24/7 Operation**: Continuous operation with daily reset
- **Timezone Support**: Configurable timezone offset for daily resets

## 📋 Requirements

- Node.js (v18 or higher)
- ETH on source chain for gas fees
- Fhenix testnet configuration

## 🛠️ Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Xerdrop-seeker/Fhenix-auto-bridge-BOT.git
   cd Fhenix-auto-bridge-BOT
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure the bot**:
   - Edit `config.json` with your settings
   - Set environment variable:
     ```
     PRIVATE_KEY=0xYourPrivateKeyHere
     ```

4. **Run the bot**:
   ```bash
   node main.js
   ```

## ⚙️ Configuration (config.json)

```json
{
  "RPC_URL": "your_rpc_endpoint",
  "CHAIN_ID": 123,
  "MIN_TX_PER_DAY": 5,
  "MAX_TX_PER_DAY": 10,
  "MIN_AMOUNT_ETH": 0.001,
  "MAX_AMOUNT_ETH": 0.005,
  "MIN_DELAY_SEC": 300,
  "MAX_DELAY_SEC": 900,
  "PRIORITY_FEE_GWEI": 2,
  "TIMEZONE_OFFSET_MIN": 0,
  "PROXY_ADDRESS": "0xYourProxyContractAddress"
}
```

## 🔧 Configuration Options

- `RPC_URL`: Your Ethereum RPC endpoint
- `CHAIN_ID`: Network chain ID
- `MIN_TX_PER_DAY`/`MAX_TX_PER_DAY`: Daily transaction range
- `MIN_AMOUNT_ETH`/`MAX_AMOUNT_ETH`: ETH amount range per transaction
- `MIN_DELAY_SEC`/`MAX_DELAY_SEC`: Delay between transactions (seconds)
- `PRIORITY_FEE_GWEI`: Priority fee in Gwei
- `TIMEZONE_OFFSET_MIN`: Timezone offset in minutes for daily reset
- `PROXY_ADDRESS`: Bridge proxy contract address

## 🎯 How It Works

1. **Daily Setup**: Sets random daily transaction target
2. **Transaction Execution**: 
   - Calculates optimal gas fees
   - Sends ETH to bridge contract
   - Waits for confirmation
3. **Progress Tracking**: Updates progress bar in real-time
4. **Daily Reset**: Automatically resets at midnight (local time)
5. **Continuous Operation**: Runs 24/7 without intervention

## ⚠️ Important Notes

- **Testnet Only**: Designed for Fhenix testnet environment
- **Gas Fees**: Ensure sufficient ETH for transaction fees
- **Private Key Security**: Keep your private key secure
- **Proxy Contract**: Verify the proxy address is correct
- **Use at Your Own Risk**: Understand what transactions are being executed

## 📝 File Structure

```
Fhenix-auto-bridge-BOT/
├── main.js          # Main bot script
├── config.json      # Configuration file
├── package.json     # Dependencies
└── README.md        # This file
```

## 🔍 Monitoring

The bot provides real-time output including:
- Transaction hashes
- Gas fees and estimates
- Daily progress counters
- Error messages and retries
- Countdown to next day

## 🛡️ Security

- Private key stored as environment variable only
- No sensitive data in config file

## ❓ Support

For issues and questions, please check the GitHub repository issues section.

## ⏰ Operation Cycle

The bot operates on a 24-hour cycle:
1. Sets daily transaction target (random within configured range)
2. Executes transactions with random delays
3. Resets counters at local midnight
4. Repeats indefinitely
```
