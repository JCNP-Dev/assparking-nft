# AssParking NFT - Tokenización de Retornos

Plataforma de tokenización de retornos de estacionamientos mediante NFTs en la Binance Smart Chain (BSC).

## Overview

AssParking NFT es un proyecto innovador que permite a los usuarios participar en los beneficios de una plataforma de estacionamientos a través de la adquisición de NFTs. Cada NFT representa una participación en los ingresos generados por los estacionamientos.

El contrato inteligente gestiona:
- El minteo de NFTs (con un límite máximo de 1,000 NFTs).
- El cobro en USDT (precio fijo de 100 USDT por NFT).
- La distribución de los fondos recaudados a los holders de los NFTs de manera proporcional a su participación.

## Tech Stack

- Solidity ^0.8.20
- Foundry (Forge, Cast, Anvil)
- OpenZeppelin Contracts (ERC721, Ownable, ReentrancyGuard, SafeERC20)
- Binance Smart Chain (BSC)

## Smart Contracts

| Contract | Description |
|----------|-------------|
| `AssParkingMainnet.sol` | Contrato principal ERC721 que maneja el minteo, cobro en USDT y distribución de retornos. |

## Key Features

- **USDT Integration:** Compras y distribuciones se realizan utilizando USDT (BEP-20).
- **Proportional Distribution:** Los retornos se distribuyen automáticamente a los holders basándose en la cantidad de NFTs que poseen.
- **Batch Minting:** Permite mintear múltiples NFTs en una sola transacción (hasta un límite definido).
- **Secure Fund Management:** Utiliza `SafeERC20` para las transferencias de tokens y `ReentrancyGuard` para prevenir ataques de reentrada durante la distribución.

## Security Considerations

- **Reentrancy Protection:** Todas las funciones que transfieren fondos (como `distribute`) están protegidas con `nonReentrant`.
- **Access Control:** Funciones administrativas (como la distribución de fondos) están restringidas al propietario del contrato mediante `onlyOwner`.
- **Safe Token Transfers:** Uso de `SafeERC20` para interactuar con el contrato de USDT, previniendo fallos silenciosos en las transferencias.

## Testing

```bash
# Run all tests
forge test

# Run with verbosity
forge test -vvv
```

### Test Coverage

| Type | Description | Status |
|------|-------------|--------|
| Unit Tests | Core function testing | ✅ |
| Fuzz Tests | Random input testing | ✅ |
| Fork Tests | BSC Mainnet fork testing | ✅ |

## Deployment

```bash
# Deploy to BSC Mainnet
forge script script/Deploy.s.sol --rpc-url $BSC_RPC --broadcast --verify
```

## Contract Addresses

| Network | Address | Explorer |
|---------|---------|----------|
| BSC Mainnet | `0x268F6E5DeCa85b91544f54848673091C05A29a49` | [View on BscScan](https://bscscan.com/address/0x268F6E5DeCa85b91544f54848673091C05A29a49) |

## License

MIT
