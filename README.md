# ROFL Plugin

The ROFL plugin provides integration with the [Oasis ROFL (Runtime OFfchain Logic)](https://oasis.net/decentralized-ai) framework for secure cryptographic key generation and management. It enables Eliza agents to generate various types of cryptographic keys through a Unix domain socket connection to the ROFL service running in a Trusted Execution Environment (TEE).

## About ROFL & Oasis Protocol

**ROFL (Runtime OFfchain Logic)** is Oasis Protocol's framework for building trustless offchain applications with onchain verifiability. ROFL enables developers to:

- **Run apps offchain** with heavy computation while maintaining **onchain trust**
- **Ensure privacy** through Trusted Execution Environments (TEEs) 
- **Maintain verifiability** with cryptographic proofs for offchain computations
- **Access any API or AI model** with confidential data processing
- **Deploy on any blockchain** with ready-made templates

### Key Benefits of ROFL:
- **Private & Decentralized**: No performance penalty with offchain processing
- **Verifiable**: Cryptographic proof for all computations  
- **Confidential**: Protects sensitive data in TEEs
- **Efficient**: Reduces gas costs significantly
- **Trustless**: No need for third-party trust
- **Flexible**: Supports AI agents, inference, oracles, bridges, and more

### ROFL Use Cases:
- **AI Agents & AI Inference/Training**: Build autonomous agents with private data processing
- **Oracles, Bridges & Light Clients**: Connect blockchains securely and privately  
- **Intent Solvers & Chain Abstraction**: Simplify cross-chain interactions
- **Defense in Depth**: Enhanced security for sequencers and ZK-provers
- **Private Trading**: Selectively encrypt trading parameters to avoid MEV

Learn more at [oasis.net/decentralized-ai](https://oasis.net/decentralized-ai)

### ROFL Mainnet & TDX Support

**ROFL mainnet is now live!** The framework supports Intel's latest confidential computing technology, **Trusted Domain Extension (TDX)**, providing enhanced security and performance for TEE applications. This enables:

- **Trustless offchain apps** with verifiable execution
- **Enhanced privacy** through hardware-level isolation
- **Streamlined TEE development** with ready-made templates
- **Limitless composability** - anything that can be written in software can be a ROFL application

## Features

- Generate cryptographic keys with different algorithms:
  - `raw-256`: Generate 256 bits of entropy
  - `raw-384`: Generate 384 bits of entropy
  - `ed25519`: Generate an Ed25519 private key
  - `secp256k1`: Generate a Secp256k1 private key
- Automatic key generation using agent ID
- Secure communication via Unix domain socket

## Configuration

### Environment Variables

The ROFL plugin requires the following environment variables:

#### Required Variables

```bash
# Enable the ROFL plugin
ROFL_PLUGIN_ENABLED=true
```

#### Optional Variables

```bash
# Enable mock mode for development/testing (bypasses actual ROFL service)
MOCK_ROFL_SERVICE=true
```

### System Requirements

- **ROFL Service**: The plugin requires the ROFL service to be running and accessible via the Unix domain socket at `/run/rofl-appd.sock`
- **TEE Environment**: For production use, the application should be deployed in a Trusted Execution Environment with Intel TDX support
- **Development Mode**: When `MOCK_ROFL_SERVICE=true`, the plugin will use a mock private key for testing without requiring the actual ROFL service

### ROFL Deployment Configuration

When deploying with ROFL, the following secrets should be configured using the Oasis CLI:

```bash
# Basic Eliza Configuration
oasis rofl secret set CHARACTERS "characters/your-character.character.json"
oasis rofl secret set SERVER_PORT "3000"
oasis rofl secret set UI_PORT "5173"
oasis rofl secret set OPENAI_API_KEY "sk-proj-YOUR_API_KEY"

# ROFL Plugin Configuration
oasis rofl secret set ROFL_PLUGIN_ENABLED "true"

# Update the ROFL application after setting secrets
oasis rofl update
```

For a complete list of available configuration options, refer to the [QUICKSTART.md](./QUICKSTART.md) file.

## Usage

### As an Action

The plugin provides a `GET_AGENT_PUBLIC_ADDRESS` action that can be used to get the public address of the agent.

```
User: Show me the agent public address
System: Here is the agent public address: <address>
```

### As a Provider

The plugin provides an agent public address generation provider that uses the agent's unique ID to automatically create a secp256k1 private key. This private key forms the basis for establishing an agent wallet client that manages transaction and message signing operations.

## Error Handling

The plugin includes comprehensive error handling:

- Validates socket availability before attempting operations
- Provides detailed error messages for troubleshooting
- Logs errors for monitoring and debugging

## Security Considerations

The ROFL plugin leverages Oasis Protocol's robust security model:

- **Trusted Execution Environment (TEE)**: All operations run within Intel TDX-enabled secure enclaves
- **Unix Domain Socket**: Secure local communication via `/run/rofl-appd.sock`
- **Cryptographic Verification**: All offchain computations are cryptographically verifiable
- **Hardware-level Isolation**: TDX provides hardware-enforced confidentiality and integrity
- **No Third-party Trust**: Trustless execution without relying on external validators
- **Private Key Security**: Keys are generated and stored securely within the TEE environment
- **Selective Encryption**: Sensitive data remains encrypted and protected from MEV attacks

## Testing with Eliza Agent UI

This section guides you through testing the Eliza Agent UI with a deployed ROFL application.

### Prerequisites

- A deployed ROFL application on a TDX-enabled server (see [Deployment to TEE environment](/README.md#deployment-to-tee-environment) section above)
- Access to the server's hostname and port 5173

### Steps to Test

1. **Deploy ROFL App**

   - Follow the steps in the [Deployment to TEE environment](/README.md#deployment-to-tee-environment) section to deploy your ROFL application
   - Ensure all environment variables and secrets are properly configured

2. **Access the Agent UI**

   - Wait a few seconds for the application to start up
   - Open your web browser and navigate to:

   ```
   http://HOSTNAME:5173/
   ```

   ![Agent UI Login Screen](./docs/assets/agent-ui-login.png)

3. **Select Agent**

   - From the available agents, select the `StaffEngineer` agent
   - Click the "Chat" button to start a conversation

4. **Display the agent wallet address**

   - In the chat interface, type the following message:

   ```
   Show me the agent wallet address
   ```

   ![Chat Interface](./docs/assets/agent-public-address.png)

5. **Using the public address**
   - Copy the generated public address
   - You can fund this address on the Oasis network and utilize other plugins like Accumulated Finance, Bitprotocol, Neby, or Thorn to interact with the agent wallet via the agent UI.
   - Visit [Oasis Explorer](https://explorer.oasis.io/) to get more information about the agent wallet.

## Additional Resources

### Official Oasis Links
- **Oasis ROFL Framework**: [oasis.net/decentralized-ai](https://oasis.net/decentralized-ai)
- **Oasis SDK**: [github.com/oasisprotocol/oasis-sdk](https://github.com/oasisprotocol/oasis-sdk)
- **Oasis CLI**: [github.com/oasisprotocol/cli/releases](https://github.com/oasisprotocol/cli/releases)
- **ROFL Documentation**: [docs.oasis.io/general/manage-tokens/cli/rofl](https://docs.oasis.io/general/manage-tokens/cli/rofl)
- **ROFL Deployment Guide**: [docs.oasis.io/build/rofl/deployment](https://docs.oasis.io/build/rofl/deployment)

### Network Resources
- **Oasis Explorer**: [explorer.oasis.io](https://explorer.oasis.io/)
- **Testnet Faucet**: [faucet.testnet.oasis.dev](https://faucet.testnet.oasis.dev/)

### Troubleshooting

If you encounter any issues:

- Ensure the ROFL application is properly deployed and running
- Check that all required environment variables are set
- Verify network connectivity to the server
- Check the application logs for any error messages
