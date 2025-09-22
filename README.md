# QuantumBridge

QuantumBridge is a cross-chain Automated Market Maker (AMM) liquidity pool built on the Stacks blockchain, designed with enhanced security measures to prepare for post-quantum cryptography threats. The protocol enables decentralized token swapping, liquidity provision, and cross-chain bridging capabilities.

## Features

- **Automated Market Maker (AMM)**: Constant product formula-based token swapping
- **Liquidity Pools**: Create and manage token pairs with customizable parameters
- **Cross-Chain Bridge Support**: Enable liquidity pools for cross-chain operations
- **Post-Quantum Security**: Built-in quantum signature verification system
- **LP Token System**: Fungible tokens representing liquidity provider shares
- **Fee Management**: Configurable trading fees (default 0.3%)
- **Emergency Controls**: Pause/unpause functionality for security
- **Slippage Protection**: Minimum output guarantees for all operations

## Technical Specifications

- **Blockchain**: Stacks
- **Language**: Clarity (Version 2)
- **Epoch**: 2.5
- **Token Standard**: SIP-010 Fungible Token (quantum-lp-token)
- **Fee Structure**: 0.3% trading fee (3/1000)
- **Minimum Liquidity**: 1000 units to prevent division by zero

## Architecture

### Core Components

1. **Liquidity Pools**: Store token pairs, reserves, and metadata
2. **LP Token System**: Tracks liquidity provider ownership
3. **Cross-Chain Bridges**: Manage external chain connections
4. **Quantum Security Layer**: Post-quantum signature verification
5. **Permission System**: User access control and verification

### Data Structures

- **liquidity-pools**: Pool metadata including reserves, fees, and security flags
- **lp-balances**: Individual liquidity provider token balances
- **cross-chain-bridges**: Registered bridge addresses and verification status
- **quantum-signatures**: Verified quantum-resistant signatures
- **user-permissions**: Access control for advanced features

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) CLI tool
- Node.js (v16 or higher)
- TypeScript

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd QuantumBridge
```

2. Navigate to the contract directory:
```bash
cd QuantumBridge_contract
```

3. Install dependencies:
```bash
npm install
```

4. Run tests:
```bash
npm test
```

5. Deploy to testnet:
```bash
clarinet deploy --testnet
```

## Usage Examples

### Creating a Liquidity Pool

```clarity
;; Create a new pool with initial liquidity
(contract-call? .QuantumBridge create-pool
    'SP000000000000000000002Q6VF78.token-a  ;; Token A contract
    'SP000000000000000000002Q6VF78.token-b  ;; Token B contract
    u1000000                                  ;; Initial amount A
    u2000000)                                 ;; Initial amount B
```

### Adding Liquidity

```clarity
;; Add liquidity to existing pool
(contract-call? .QuantumBridge add-liquidity
    u1                  ;; Pool ID
    u500000             ;; Amount A to add
    u1000000            ;; Amount B to add
    u400000)            ;; Minimum LP tokens expected
```

### Token Swapping

```clarity
;; Swap tokens in a pool
(contract-call? .QuantumBridge swap
    u1                                        ;; Pool ID
    'SP000000000000000000002Q6VF78.token-a   ;; Input token
    u100000                                   ;; Input amount
    u190000)                                  ;; Minimum output amount
```

### Removing Liquidity

```clarity
;; Remove liquidity from pool
(contract-call? .QuantumBridge remove-liquidity
    u1          ;; Pool ID
    u500000     ;; LP tokens to burn
    u400000     ;; Minimum amount A expected
    u800000)    ;; Minimum amount B expected
```

## Contract Functions Documentation

### Public Functions

#### Core AMM Functions

- **create-pool**(token-a, token-b, initial-a, initial-b) → pool-id
  - Creates a new liquidity pool with initial reserves
  - Returns unique pool identifier

- **add-liquidity**(pool-id, amount-a, amount-b, min-lp-tokens) → {amount-a, amount-b, lp-tokens}
  - Adds liquidity to existing pool
  - Calculates optimal amounts and mints LP tokens

- **remove-liquidity**(pool-id, lp-tokens, min-amount-a, min-amount-b) → {amount-a, amount-b}
  - Removes liquidity and burns LP tokens
  - Returns underlying token amounts

- **swap**(pool-id, token-in, amount-in, min-amount-out) → amount-out
  - Executes token swap with slippage protection
  - Applies trading fees automatically

#### Cross-Chain Functions

- **enable-cross-chain**(pool-id) → bool
  - Enables cross-chain bridging for a pool (owner only)
  - Requires quantum security verification

- **register-bridge**(target-chain-id, bridge-address, quantum-verified) → bool
  - Registers new cross-chain bridge (owner only)
  - Links external chain addresses

#### Security Functions

- **verify-quantum-signature**(tx-hash, signature, public-key) → bool
  - Verifies post-quantum cryptographic signatures
  - Stores verification results

- **pause-contract**() → bool
  - Emergency pause all operations (owner only)

- **unpause-contract**() → bool
  - Resume normal operations (owner only)

### Read-Only Functions

- **get-pool**(pool-id) → pool-data | none
- **get-lp-balance**(pool-id, holder) → uint
- **get-swap-amount-out**(pool-id, token-in, amount-in) → uint | error
- **get-total-pools**() → uint
- **is-paused**() → bool
- **is-quantum-secured**() → bool
- **get-bridge**(target-chain-id) → bridge-data | none
- **is-quantum-signature-verified**(tx-hash) → bool

## Deployment Guide

### Testnet Deployment

1. Configure testnet settings in `settings/Testnet.toml`
2. Deploy contract:
```bash
clarinet deploy --testnet
```

### Mainnet Deployment

1. Update `settings/Mainnet.toml` with production parameters
2. Verify contract bytecode:
```bash
clarinet check
```
3. Deploy to mainnet:
```bash
clarinet deploy --mainnet
```

### Post-Deployment Setup

1. Initialize quantum security settings
2. Register authorized bridge contracts
3. Set up initial liquidity pools
4. Configure fee parameters if needed

## Security Considerations

### Smart Contract Security

- **Access Control**: Owner-only functions for critical operations
- **Input Validation**: Comprehensive parameter checking
- **Slippage Protection**: Minimum output guarantees
- **Emergency Pause**: Circuit breaker for critical situations
- **Reentrancy Protection**: Single-transaction execution model

### Post-Quantum Readiness

- **Quantum Signature Verification**: Framework for post-quantum signatures
- **Bridge Security**: Quantum verification requirements for cross-chain ops
- **Future-Proof Design**: Modular architecture for cryptographic upgrades

### Best Practices

- Always verify pool parameters before interacting
- Use appropriate slippage tolerances (1-3% recommended)
- Monitor quantum verification status for cross-chain operations
- Keep private keys secure and consider quantum-resistant storage

### Known Limitations

- Quantum signature verification is currently simulated
- Cross-chain bridging requires external oracle services
- Pool creation is unrestricted (consider governance in production)

## Testing

Run the comprehensive test suite:

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch
```

Test coverage includes:
- Pool creation and management
- Liquidity operations (add/remove)
- Token swapping with various scenarios
- Cross-chain functionality
- Security and access controls
- Error handling and edge cases

## Contributing

1. Fork the repository
2. Create a feature branch
3. Implement changes with tests
4. Run the full test suite
5. Submit a pull request

Ensure all tests pass and follow Clarity best practices.

## License

This project is licensed under the ISC License.

## Disclaimer

This is experimental software. Use at your own risk. The post-quantum cryptography features are preparatory and not yet production-ready. Always conduct thorough security audits before mainnet deployment.