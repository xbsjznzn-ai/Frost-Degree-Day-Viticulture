# Frost-Degree-Day-Viticulture

Parametric crop insurance for vineyards based on accumulated frost degree-days during bud break.

## Overview

This smart contract system provides parametric insurance coverage for vineyard operators, protecting against frost damage during critical phenological stages. The system uses accumulated frost degree-days (FDD) as a quantifiable metric to trigger automated payouts when temperatures drop below critical thresholds during vulnerable growth periods.

## Problem Statement

Vineyard operators face significant financial risk from spring frost events that occur during bud break. Traditional crop insurance requires manual damage assessment, leading to delayed payouts and disputes. This parametric solution automates the process by using objective temperature data and growing degree-day models.

## System Architecture

The system consists of three interconnected smart contracts:

### 1. Frost Degree Oracle (`frost-degree-oracle.clar`)
- Aggregates hourly temperature data into frost degree-days
- Tracks temperature readings by vineyard block
- Calculates accumulated FDD when temperatures fall below base threshold (typically 0°C/32°F)
- Provides data feeds for payout calculation

### 2. Phenology Stage Oracle (`phenology-stage-oracle.clar`)
- Determines bud break timing using growing degree-day models
- Incorporates field reports and observations
- Identifies vulnerable phenological windows
- Maps growth stages to frost sensitivity levels

### 3. Yield Loss Payouts (`yield-loss-payouts.clar`)
- Processes payout claims based on frost severity
- Scales compensation to accumulated FDD during vulnerable periods
- Manages policyholder registrations and coverage terms
- Executes automated payments when thresholds are exceeded

## Key Features

- **Automated Triggers**: No manual claims process required
- **Transparent Data**: All temperature readings and calculations on-chain
- **Parametric Design**: Payouts based purely on measurable weather data
- **Block-Level Precision**: Coverage tailored to specific vineyard blocks
- **Phenology-Aware**: Accounts for actual growth stage vulnerability

## Use Cases

1. **Spring Frost Coverage**: Protection during critical bud break period
2. **Multi-Block Management**: Different coverage for various vineyard blocks
3. **Staged Payouts**: Graduated compensation based on frost severity
4. **Risk Pooling**: Multiple growers can participate in shared risk pools

## Technical Specifications

- **Blockchain**: Stacks (Bitcoin L2)
- **Language**: Clarity
- **Contract Standard**: No cross-contract calls, standalone implementations
- **Data Types**: uint (FDD values), principal (policyholders), tuple (structured data)

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Basic understanding of Clarity smart contracts
- Node.js for running tests

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Frost-Degree-Day-Viticulture

# Install dependencies
npm install

# Run Clarinet checks
clarinet check
```

### Testing

```bash
# Run contract tests
clarinet test

# Check contract syntax
clarinet check
```

## Contract Interactions

### Recording Temperature Data
Temperature data providers submit hourly readings to the frost-degree-oracle contract.

### Registering Policies
Vineyard operators register their blocks and coverage terms in the yield-loss-payouts contract.

### Automatic Payouts
When FDD thresholds are exceeded during vulnerable phenological windows, payouts are automatically triggered.

## Security Considerations

- All data providers must be authorized
- Payout thresholds are immutable once policy is active
- No external dependencies or oracle manipulation risks
- All calculations performed on-chain for transparency

## Development Roadmap

- [x] Core contract architecture
- [x] FDD calculation logic
- [x] Phenology stage tracking
- [x] Payout distribution system
- [ ] Integration with weather data providers
- [ ] Multi-season support
- [ ] Advanced risk pooling mechanisms

## Contributing

Contributions are welcome! Please follow standard Clarity development practices and ensure all tests pass before submitting pull requests.

## License

MIT License - See LICENSE file for details

## Contact

For questions or support, please open an issue in the repository.

---

**Disclaimer**: This system is designed for parametric insurance applications. Users should understand the risks and limitations of automated payout systems.
