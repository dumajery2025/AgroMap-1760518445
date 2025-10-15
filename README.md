# AgroMap: Blockchain Agri Drone Mapping System 🗂️

## Overview

AgroMap is a blockchain-based agricultural drone mapping system that provides transparent proof of farmland coverage. The system enables farmers, agricultural cooperatives, and regulatory bodies to verify and track drone-based agricultural activities across farmland areas.

## Project Concept

The AgroMap system addresses the need for verifiable, transparent tracking of agricultural drone operations. Key use cases include:

- **Crop Monitoring**: Proof of regular field surveillance
- **Pesticide Application**: Verification of treatment coverage
- **Yield Assessment**: Documentation of harvest area coverage  
- **Compliance Reporting**: Regulatory proof of agricultural practices
- **Insurance Claims**: Verified evidence of field conditions

## System Architecture

### Core Components

1. **Agro-Map Contract (`agro-map.clar`)**
   - Main contract for farmland mapping and coverage tracking
   - Manages field registrations and mapping sessions
   - Tracks coverage areas and completion status

2. **Drone Registry Contract (`drone-registry.clar`)**  
   - Handles drone registration and operator management
   - Maintains drone specifications and operational status
   - Manages operator certifications and permissions

## Key Features

### 🚁 Drone Management
- Register drones with specifications (model, capacity, sensors)
- Track drone operational status and maintenance records
- Manage certified operators and their permissions

### 🗺️ Field Mapping
- Register farmland areas with GPS coordinates
- Create mapping sessions with defined coverage goals
- Track real-time progress and completion rates

### 📊 Coverage Verification
- Immutable proof of area coverage with timestamps
- GPS coordinate validation for mapped areas
- Coverage percentage calculations and reporting

### 🔐 Access Control
- Field owner permissions and delegation
- Operator certification requirements
- Administrative controls for system management

## Data Structures

### Field Information
```clarity
{
  field-id: uint,
  owner: principal,
  total-area: uint,
  coordinates: {lat: int, lng: int},
  status: (string-ascii 20)
}
```

### Mapping Session
```clarity
{
  session-id: uint,
  field-id: uint,
  drone-id: uint,
  operator: principal,
  coverage-percentage: uint,
  start-time: uint,
  completion-time: (optional uint)
}
```

### Drone Registry
```clarity
{
  drone-id: uint,
  owner: principal,
  model: (string-ascii 50),
  max-coverage-area: uint,
  operational-status: (string-ascii 20)
}
```

## Smart Contract Functions

### Field Management
- `register-field`: Register new farmland area
- `get-field-info`: Retrieve field details
- `update-field-status`: Modify field operational status

### Mapping Operations  
- `start-mapping-session`: Initialize new coverage session
- `update-coverage`: Record mapping progress
- `complete-session`: Finalize coverage session

### Drone Registry
- `register-drone`: Add new drone to system
- `certify-operator`: Approve drone operators
- `get-drone-info`: Retrieve drone specifications

### Verification Functions
- `verify-coverage`: Validate coverage claims
- `get-session-history`: Retrieve mapping records
- `calculate-total-coverage`: Compute area statistics

## Installation & Setup

### Prerequisites
- Clarinet CLI tool installed
- Basic understanding of Clarity smart contracts
- Access to Stacks blockchain environment

### Quick Start

1. **Clone and Setup**
   ```bash
   cd ~/Documents/October
   echo "y" | clarinet new AgroMap
   cd AgroMap
   ```

2. **Create Contracts**
   ```bash
   clarinet contract new agro-map
   clarinet contract new drone-registry
   ```

3. **Validate Contracts**
   ```bash
   clarinet check
   ```

4. **Run Tests**
   ```bash
   clarinet test
   ```

## Usage Examples

### Register a Field
```clarity
(contract-call? .agro-map register-field 
  u1000 ;; 1000 square meter area
  {lat: 40123456, lng: -73987654} ;; GPS coordinates
  "corn-field" ;; field type
)
```

### Start Mapping Session
```clarity
(contract-call? .agro-map start-mapping-session
  u1 ;; field-id
  u101 ;; drone-id  
  'SP1OPERATOR ;; operator principal
)
```

### Update Coverage
```clarity
(contract-call? .agro-map update-coverage
  u1 ;; session-id
  u75 ;; coverage percentage (75%)
)
```

## Testing

The project includes comprehensive test suites:

- **Unit Tests**: Individual function validation
- **Integration Tests**: Cross-contract interactions  
- **Coverage Tests**: Area calculation verification
- **Permission Tests**: Access control validation

## Configuration Files

### Clarinet.toml
Project configuration with contract deployments and network settings.

### Package.json  
Node.js dependencies for testing infrastructure and development tools.

### Network Settings
- `Devnet.toml`: Local development configuration
- `Testnet.toml`: Stacks testnet deployment settings  
- `Mainnet.toml`: Production network configuration

## Development Roadmap

### Phase 1: Core Implementation ✅
- Basic field registration and drone management
- Coverage tracking and verification
- Access control and permissions

### Phase 2: Enhanced Features (Future)
- Multi-field batch operations
- Advanced coverage analytics
- Integration with IoT sensors

### Phase 3: Ecosystem Integration (Future)
- Insurance company APIs
- Government compliance reporting
- Agricultural marketplace integration

## Contributing

We welcome contributions to the AgroMap project. Please follow these guidelines:

1. Fork the repository
2. Create feature branches for new functionality
3. Write comprehensive tests for all changes
4. Submit pull requests with detailed descriptions

## Security Considerations

- All GPS coordinates are stored as integers for precision
- Field ownership verification required for all operations
- Drone operator certification mandatory for mapping sessions
- Immutable coverage records prevent data manipulation

## License

This project is open source and available under the MIT License.

## Support

For technical support, documentation, or partnership inquiries:
- GitHub Issues: Report bugs and feature requests
- Documentation: Comprehensive guides and API references
- Community: Developer discussions and best practices

---

**AgroMap**: Bringing transparency and trust to agricultural drone operations through blockchain technology.