# ProxyMesh 🌐

**Load Balancer** - Round-robin, health checks.

## Features

- **⚖️ Load Balancing** - Round-robin, least connections
- **❤️ Health Checks** - Monitor backends
- **🛤️ Routing** - Path-based routing

## Installation

```bash
npm install proxymesh
```

## Usage

```typescript
import { LoadBalancer, HealthCheck } from 'proxymesh';

const lb = new LoadBalancer(['http://server1:3000', 'http://server2:3000']);

// Get next server
const target = lb.roundRobin();
console.log(target); // 'http://server1:3000'

// Health check
const health = new HealthCheck();
const status = health.check('http://server1:3000');
console.log(status); // { healthy: true, latency: 10 }
```

## Algorithms

| Algorithm | Description |
|-----------|-------------|
| `roundRobin()` | Cyclical |
| `leastConn()` | Fewest connections |

## License

MIT
