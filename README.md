# SolBox

Pre-configured Docker containers with everything you need for Solana development: CLI tools, Anchor, Rust, and a local validator.

## Overview

SolBox provides a consistent, reproducible development environment for Solana projects. One command gets you up and running with all the tools you need.

## Features

- 🐳 Docker-based development environment
- 🦀 Rust toolchain with Solana CLI
- ⚓ Anchor framework pre-installed
- 🔧 Local validator ready to go
- 📦 Common dependencies included
- 🔄 Easy version switching
- 🚀 Example programs included
- 💾 Persistent workspace volumes

## Quick Start

```bash
# Pull and run SolBox
docker run -it -v $(pwd):/workspace solbox/solana-dev:latest

# Or use docker-compose
docker-compose up -d
```

## What's Included

- **Solana CLI** (v1.18.x)
- **Anchor** (v0.30.x)
- **Rust** (stable)
- **Node.js** (v20 LTS)
- **Yarn** & **npm**
- **Git**
- **Common tools**: jq, curl, wget

## Usage

### Start Local Validator

```bash
# Inside the container
solana-test-validator
```

### Create New Anchor Project

```bash
anchor init my-project
cd my-project
anchor build
anchor test
```

### Run Example Programs

```bash
cd /examples/hello-world
anchor test
```

## Docker Compose

```yaml
version: '3.8'
services:
  solana-dev:
    image: solbox/solana-dev:latest
    volumes:
      - ./workspace:/workspace
      - solana-config:/root/.config/solana
      - cargo-cache:/usr/local/cargo/registry
    ports:
      - "8899:8899"  # RPC
      - "8900:8900"  # WebSocket
    command: tail -f /dev/null
```

## Available Tags

- `latest` - Latest stable versions
- `v1.18` - Solana 1.18.x
- `anchor-0.30` - Anchor 0.30.x
- `slim` - Minimal installation

## Building Locally

```bash
git clone https://github.com/yourusername/solbox.git
cd solbox
docker build -t solbox .
```

## Environment Variables

```bash
# Set Solana cluster
SOLANA_CLUSTER=devnet

# Set Anchor provider
ANCHOR_PROVIDER_URL=http://localhost:8899
ANCHOR_WALLET=/root/.config/solana/id.json
```

## Included Examples

- Hello World program
- Token minting
- NFT creation
- Simple escrow
- Counter program

## VS Code Integration

Use the Dev Containers extension:

```json
{
  "name": "Solana Development",
  "image": "solbox/solana-dev:latest",
  "extensions": [
    "rust-lang.rust-analyzer",
    "serayuzgur.crates"
  ]
}
```

## Troubleshooting

**Validator won't start?**
```bash
rm -rf test-ledger
solana-test-validator --reset
```

**Permission issues?**
```bash
docker run --user $(id -u):$(id -g) ...
```

## Contributing

Help improve SolBox! Submit issues or PRs for:
- New tool additions
- Version updates
- Example programs
- Documentation improvements

## License

MIT
