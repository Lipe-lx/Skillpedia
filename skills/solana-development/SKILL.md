---
name: solana-development
description: Use this skill when working with Solana blockchain development projects. This includes setting up new Solana/Anchor projects, resolving version conflicts between Rust/Solana CLI/Anchor/web3.js, troubleshooting build errors, configuring development environments, and ensuring compatibility between all toolchain components. Trigger for any Solana development setup, version conflict resolution, or build issues.
license: MIT
---

# Solana Development Setup & Version Management Guide

## Overview

This guide provides comprehensive version compatibility matrices and setup instructions for Solana development. It addresses the most common pain points: version conflicts, dependency mismatches, and toolchain compatibility issues.

**Last Updated**: February 2025  
**Recommended Stack (Feb 2025)**: Rust 1.85.0+ | Solana CLI 2.1.15+ (Agave) | Anchor 0.32.1 | Node.js 23.9.0+

---

## 🎯 Quick Start: Recommended Setup (2025)

### One-Command Installation (Recommended)
```bash
# Installs Rust, Solana CLI, Anchor CLI, Node.js, Yarn, and Surfpool
curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash
```

**Expected Output**:
```
Installed Versions:
Rust: rustc 1.85.0+ (or newer)
Solana CLI: solana-cli 2.1.15+ (Agave)
Anchor CLI: anchor-cli 0.32.1
Node.js: v23.9.0+
Yarn: 1.22.1
```

### Verify Installation
```bash
rustc --version && solana --version && anchor --version && node --version && yarn --version
```

---

## 📊 Version Compatibility Matrix

### **CRITICAL COMPATIBILITY TABLE (Feb 2025)**

| Solana CLI | Anchor | Rust (System) | Rust (Solana) | Node.js | @solana/web3.js | Status |
|------------|--------|---------------|---------------|---------|-----------------|--------|
| **2.1.15+** (Agave) | **0.32.1** | **1.85.0+** | 1.79.0-dev | 23.9.0+ | 1.95.8+ (v1) or 2.0.0+ (v2) | ✅ **RECOMMENDED** |
| 2.0.x | 0.30.1+ | 1.75.0+ | 1.68.0-dev | 20.0.0+ | 1.95.8+ | ✅ Works |
| 1.18.x | 0.29.0 | 1.75.0+ | 1.68.0-dev | 18.0.0+ | 1.91.0-1.95.5 | ⚠️ Legacy |
| 1.17.x | 0.28.0 | 1.68.0+ | 1.68.0-dev | 16.0.0+ | 1.87.0+ | ⚠️ Legacy |
| 1.16.x | 0.27.0 | 1.68.0+ | 1.62.0-dev | 16.0.0+ | 1.78.0+ | ⚠️ Legacy |

### **Key Version Notes**

1. **Rust Versions**: You need TWO versions:
   - **System Rust** (`rustc --version`): Used for development, should be 1.85.0+
   - **Solana Rust** (internal): Bundled with Solana CLI, usually 1.79.0-dev

2. **Agave vs Solana CLI**: 
   - Agave is the new maintained fork (recommended)
   - Solana Labs repo was archived Jan 22, 2025
   - Use `agave-install` for new installations

3. **Anchor 0.32.x Requirements**:
   - Rust 1.89.0+ required for IDL building (stable feature)
   - `idl-build` feature must be in Cargo.toml
   - IDL automatically uploaded on `anchor deploy`
   - Uses `solana-verify` for verifiable builds

4. **@solana/web3.js**:
   - v1.95.8+ is stable (v1.x line)
   - v2.0.0+ is new recommended version (breaking changes)
   - Anchor currently works with v1.x (v2 support coming)
   - **SECURITY**: Always use 1.95.8+, versions 1.95.6-1.95.7 were compromised

---

## 🔧 Component-Specific Setup

### 1. Rust Installation

```bash
# Install Rust via rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y

# Reload PATH
source "$HOME/.cargo/env"

# Verify
rustc --version  # Should be 1.85.0 or newer
```

**Important**: Solana uses its own Rust compiler internally (1.79.0-dev). This is normal and expected.

### 2. Solana CLI Installation (Agave)

```bash
# Install latest stable (Agave)
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"

# Or specific version
sh -c "$(curl -sSfL https://release.anza.xyz/v3.1.8/install)"

# Add to PATH (if prompted)
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"

# Verify
solana --version  # Should show "Agave" client
```

**Update Solana CLI**:
```bash
agave-install update
# Or: solana-install update (legacy command)
```

**Switch Networks**:
```bash
# Localhost
solana config set --url localhost

# Devnet
solana config set --url devnet

# Mainnet-beta
solana config set --url mainnet-beta
```

### 3. Anchor Framework Installation

```bash
# Install Anchor Version Manager (AVM)
cargo install --git https://github.com/coral-xyz/anchor avm --locked

# Install latest Anchor
avm install latest
avm use latest

# Or specific version
avm install 0.32.1
avm use 0.32.1

# Verify
anchor --version  # Should be 0.32.1
```

**Anchor 0.32.x Cargo.toml Requirements**:
```toml
[package]
name = "your-program"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "lib"]
name = "your_program"

[features]
default = []
cpi = ["no-entrypoint"]
no-entrypoint = []
no-idl = []
no-log-ix-name = []
idl-build = ["anchor-lang/idl-build"]

[dependencies]
anchor-lang = "0.32.1"
```

### 4. Node.js & Package Managers

```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install 23
nvm use 23

# Install Yarn
npm install -g yarn

# Verify
node --version  # Should be v23.x or newer
yarn --version
```

### 5. Frontend Dependencies

**For Web3.js v1.x (current Anchor default)**:
```bash
npm install @solana/web3.js@^1.95.8
```

**For Web3.js v2.x (new modern SDK)**:
```bash
npm install @solana/web3.js@2
# Or specific packages:
npm install @solana/addresses @solana/transactions @solana/rpc
```

**Wallet Adapters**:
```bash
npm install @solana/wallet-adapter-react \
  @solana/wallet-adapter-react-ui \
  @solana/wallet-adapter-wallets \
  @solana/wallet-adapter-base
```

---

## 🐛 Common Issues & Solutions

### Issue 1: Rust Version Mismatch

**Error**:
```
error: package `solana-program v1.18.22` cannot be built because it requires 
rustc 1.75.0 or newer, while the currently active rustc version is 1.68.0-dev
```

**Explanation**: 
- Your system Rust is fine (1.85.0+)
- Solana's **internal** Rust compiler is 1.68.0-dev or 1.79.0-dev
- This is expected behavior

**Solutions**:

1. **Update Solana CLI** (best solution):
```bash
agave-install update
# or
solana-install update
```

2. **Downgrade dependencies** (temporary fix):
```bash
cargo update -p solana-program --precise 1.17.0
```

3. **Check for hidden rust-toolchain files**:
```bash
# Remove if found
rm rust-toolchain
rm rust-toolchain.toml
```

### Issue 2: Anchor 0.32.x IDL Build Errors

**Error**:
```
Error: `idl-build` feature is missing
```

**Solution**:
Add to your program's Cargo.toml:
```toml
[features]
idl-build = ["anchor-lang/idl-build"]
```

If using other crates with IDL:
```toml
[features]
idl-build = [
    "anchor-lang/idl-build",
    "anchor-spl/idl-build",
]
```

### Issue 3: Dependency Conflicts (borsh, solana-program)

**Error**:
```
error: failed to select a version for `solana-program`
versions that meet the requirements `=2.1.0` conflict with previously selected `solana-program v2.2.1`
```

**Solution**:

1. **Never add solana-program as direct dependency**. Use Anchor's export:
```rust
// ❌ Don't do this
use solana_program;

// ✅ Do this instead
use anchor_lang::solana_program;
```

2. **Pin conflicting versions** in Cargo.toml:
```toml
[dependencies]
anchor-lang = "0.32.1"
# Don't add solana-program here!

# If absolutely needed:
solana-program = "=2.1.0"
```

3. **Clean rebuild**:
```bash
anchor clean
cargo clean
anchor build
```

### Issue 4: Web3.js Security Issue

**Important**: Versions 1.95.6 and 1.95.7 were compromised (Dec 2, 2024).

**Solution**:
```bash
# Check your version
npm list @solana/web3.js

# Update to safe version
npm install @solana/web3.js@1.95.8

# Or upgrade to v2
npm install @solana/web3.js@2
```

### Issue 5: ahash Compatibility

**Error**:
```
error: package `ahash v0.8.11` cannot be built because it requires rustc 1.60.0 or newer
```

**Solution**:
Pin ahash version in Cargo.toml:
```toml
[dependencies]
ahash = "=0.7.6"
```

### Issue 6: Wallet Adapter Webpack 5 Issues

**Error**:
```
Module not found: Error: Package path ./styles.css is not exported
```

**Solution**:
1. Copy CSS manually from wallet-adapter repo
2. Or use newer versions with Webpack 5 support
3. Configure webpack:
```javascript
// webpack.config.js
module.exports = {
  resolve: {
    fallback: {
      crypto: require.resolve('crypto-browserify'),
      stream: require.resolve('stream-browserify'),
    }
  }
}
```

---

## 🚀 Project Initialization Workflows

### Workflow 1: New Anchor Project (Modular Structure)

```bash
# Initialize project
anchor init my-solana-project
cd my-solana-project

# Project structure (Anchor 0.30+)
# programs/my-solana-project/src/
#   ├── lib.rs          # Program entrypoint
#   ├── instructions/   # Instruction handlers
#   ├── state/          # Account structures
#   ├── constants.rs    # Constants
#   └── errors.rs       # Custom errors

# Build
anchor build

# Get program ID
solana address -k target/deploy/my_solana_project-keypair.json

# Update program ID in:
# - Anchor.toml
# - programs/my-solana-project/src/lib.rs

# Rebuild with correct ID
anchor build

# Test
anchor test

# Deploy to devnet
anchor deploy --provider.cluster devnet
```

### Workflow 2: New Anchor Project (Legacy Structure)

```bash
# For older Anchor style
anchor init my-project --javascript

# Single file structure
# programs/my-project/src/lib.rs (all code in one file)
```

### Workflow 3: Anchor + React Frontend

```bash
# In project root
npx create-react-app app
cd app

# Install Solana dependencies
npm install @solana/web3.js@^1.95.8 \
  @solana/wallet-adapter-react \
  @solana/wallet-adapter-react-ui \
  @solana/wallet-adapter-wallets \
  @solana/wallet-adapter-base

# Install Anchor
npm install @coral-xyz/anchor

# Copy IDL from target/idl/my_project.json to src/idl.json
```

**React Component Example**:
```typescript
import { useConnection, useWallet } from '@solana/wallet-adapter-react';
import { Program, AnchorProvider } from '@coral-xyz/anchor';
import idl from './idl.json';

const PROGRAM_ID = 'Your_Program_ID_Here';

function MyComponent() {
  const { connection } = useConnection();
  const wallet = useWallet();

  const getProvider = () => {
    const provider = new AnchorProvider(
      connection,
      wallet,
      { preflightCommitment: 'processed' }
    );
    return provider;
  };

  const program = new Program(idl, PROGRAM_ID, getProvider());
  
  // Use program.methods to call instructions
}
```

### Workflow 4: Upgrading Existing Project

```bash
# 1. Update Rust
rustup update

# 2. Update Solana CLI
agave-install update

# 3. Update Anchor
avm install latest
avm use latest

# 4. Update Cargo.toml
# Change anchor-lang version to 0.32.1
# Add idl-build feature

# 5. Update package.json (frontend)
npm install @solana/web3.js@latest

# 6. Clean and rebuild
anchor clean
cargo clean
anchor build
```

---

## 📦 Essential Tools & Utilities

### Surfpool (Modern Test Validator)

```bash
# Install
cargo install surfpool

# Run
surfpool start

# Stop
surfpool stop
```

**Advantages over solana-test-validator**:
- Faster reset
- Better state management
- Improved logging

### Solana CLI Essentials

```bash
# Airdrop SOL (devnet/testnet)
solana airdrop 2

# Check balance
solana balance

# Create new keypair
solana-keygen new --outfile ~/my-wallet.json

# Set keypair
solana config set --keypair ~/my-wallet.json

# View current config
solana config get

# Get program account info
solana account <PROGRAM_ID>
```

### Anchor CLI Essentials

```bash
# Create new project
anchor init <name>

# Build program
anchor build

# Deploy
anchor deploy

# Test
anchor test

# Run tests without deploying
anchor test --skip-deploy

# Build without IDL
anchor build --no-idl

# Upgrade program
anchor upgrade target/deploy/program.so --program-id <PROGRAM_ID>

# Verify build
anchor verify <PROGRAM_ID>
```

---

## 🔍 Debugging & Troubleshooting

### Enable Detailed Logs

```bash
# Solana logs
export RUST_LOG=solana=debug

# Anchor logs
export RUST_LOG=anchor=debug

# Full verbose
export RUST_LOG=trace
```

### Check Program Logs

```bash
# Real-time logs
solana logs

# Specific program
solana logs --program <PROGRAM_ID>
```

### Transaction Explorer Links

- **Devnet**: `https://explorer.solana.com/tx/<TX_SIGNATURE>?cluster=devnet`
- **Mainnet**: `https://explorer.solana.com/tx/<TX_SIGNATURE>`
- **SolanaFM**: `https://solana.fm/tx/<TX_SIGNATURE>`

### Verify Program Deployment

```bash
# Check program is deployed
solana program show <PROGRAM_ID>

# Check program data size
solana program dump <PROGRAM_ID> program.dump
ls -lh program.dump
```

---

## 🎓 Best Practices

### 1. Version Locking

**package.json**:
```json
{
  "dependencies": {
    "@solana/web3.js": "1.95.8",
    "@coral-xyz/anchor": "0.32.1"
  }
}
```

**Cargo.toml**:
```toml
[dependencies]
anchor-lang = "0.32.1"
```

### 2. Environment Files

**.env**:
```
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com
ANCHOR_WALLET=~/.config/solana/id.json
PROGRAM_ID=YourProgramIdHere
```

### 3. Git Ignore

```
# Solana
target/
test-ledger/
.anchor/

# Node
node_modules/
.env

# Keypairs (NEVER commit!)
*.json
!tsconfig.json
!package.json
!idl/*.json
```

### 4. Dependency Management Strategy

1. Always use exact versions for production
2. Use `^` for minor updates in development
3. Test thoroughly before upgrading major versions
4. Check release notes for breaking changes
5. Use `cargo tree` to inspect dependency graph

### 5. Security Checklist

- [ ] Never commit private keys
- [ ] Use environment variables for sensitive data
- [ ] Verify program IDs before deployment
- [ ] Use verifiable builds for transparency
- [ ] Audit dependencies regularly
- [ ] Keep web3.js updated (security patches)

---

## 📚 Additional Resources

### Official Documentation
- Solana Docs: https://docs.solana.com
- Anchor Book: https://www.anchor-lang.com/docs
- Agave Docs: https://docs.anza.xyz
- Web3.js v2: https://solana-labs.github.io/solana-web3.js/

### Community Resources
- Solana Stack Exchange: https://solana.stackexchange.com
- Anchor GitHub: https://github.com/coral-xyz/anchor
- Solana Cookbook: https://solanacookbook.com

### Version History & Migration Guides
- Anchor Changelog: https://github.com/coral-xyz/anchor/blob/master/CHANGELOG.md
- Anchor 0.30.0 Release: https://www.anchor-lang.com/docs/updates/release-notes/0-30-0
- Anchor 0.32.0 Release: https://www.anchor-lang.com/docs/updates/release-notes/0-32-0
- Web3.js v2 Migration: https://www.anza.xyz/blog/solana-web3-js-2-release

---

## 🎯 Quick Decision Tree

```
Need to start a new project?
├─ Use quick install → curl https://solana-install.solana.workers.dev | bash
└─ Or install individually → Follow component-specific setup

Have version conflicts?
├─ Rust mismatch → Update Solana CLI (agave-install update)
├─ Anchor IDL error → Add idl-build feature
├─ Dependency conflict → Remove solana-program, use anchor_lang::solana_program
└─ Web3.js security → Update to 1.95.8+

Building production app?
├─ Lock all versions in package.json/Cargo.toml
├─ Use verifiable builds (anchor verify)
├─ Test on devnet first
└─ Monitor for security updates

Need help?
├─ Check this skill first
├─ Search Solana Stack Exchange
└─ Ask in Solana Discord
```

---

## Version History

- **v1.0 (Feb 2025)**: Initial comprehensive guide
- Based on Solana CLI 2.1.15+, Anchor 0.32.1, Rust 1.85.0+
- Includes Agave transition and web3.js security updates

---

**Remember**: When in doubt, use the recommended stack at the top of this document. The Solana ecosystem moves fast, so always verify versions with `--version` commands!
