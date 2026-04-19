# ProxyMesh 🌐

<div align="center">

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)
![TypeScript](https://img.shields.io/badge/typescript-5.0-blue.svg)

**A lightweight, flexible load balancer and proxy routing library for Node.js**

[Features](#features) • [Installation](#installation) • [Quick Start](#quick-start) • [API Reference](#api-reference) • [Examples](#examples) • [License](#license)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Installation](#installation)
4. [Quick Start](#quick-start)
5. [API Reference](#api-reference)
6. [Examples](#examples)
7. [Configuration](#configuration)
8. [Architecture](#architecture)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)
11. [Contributing](#contributing)
12. [License](#license)

---

## Overview

ProxyMesh is a modern, TypeScript-first load balancing library designed for Node.js applications. It provides essential tools for distributing traffic across multiple backend servers with support for various load balancing algorithms, health monitoring, and intelligent routing.

Whether you're building a microservices architecture, scaling a web application, or creating a high-availability system, ProxyMesh gives you the building blocks needed to manage traffic effectively.

### Why ProxyMesh?

- **Lightweight**: Minimal dependencies, small footprint
- **TypeScript Native**: Full type safety and IntelliSense support
- **Flexible**: Pluggable architecture for custom strategies
- **Performant**: Optimized for high-throughput scenarios
- **Extensible**: Easy to customize and extend

---

## Features

### ⚖️ Load Balancing Algorithms

ProxyMesh supports multiple load balancing strategies to suit different use cases:

| Algorithm | Description | Best For |
|-----------|-------------|----------|
| **Round Robin** | Cycles through servers sequentially | Uniform traffic, similar server capacity |
| **Least Connections** | Routes to server with fewest active connections | Long-lived connections, variable request durations |

### ❤️ Health Checks

Built-in health monitoring ensures traffic is only routed to healthy backends:

- **Active Checks**: Proactively probe backends at configurable intervals
- **Latency Monitoring**: Track response times for performance optimization
- **Status Reporting**: Get detailed health status for each backend

### 🛤️ Intelligent Routing

Flexible path-based routing for complex architectures:

- **Path Matching**: Route requests based on URL paths
- **Service Mapping**: Map paths to specific backend services
- **Default Routes**: Fallback handling for unmatched paths

### 🔧 Additional Features

- **Connection Pooling**: Efficient connection management
- **Retry Logic**: Automatic failover to healthy backends
- **Metrics Collection**: Built-in statistics and monitoring hooks
- **Graceful Shutdown**: Clean resource cleanup on termination
- **Request Queuing**: Queue requests during backend failures

---

## Installation

### Prerequisites

- Node.js >= 18.0.0
- npm, yarn, or pnpm

### Package Managers

```bash
# npm
npm install proxymesh

# yarn
yarn add proxymesh

# pnpm
pnpm add proxymesh
```

### TypeScript Configuration

ProxyMesh is written in TypeScript and ships with complete type definitions. No additional `@types` packages are required.

Ensure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "esModuleInterop": true
  }
}
```

---

## Quick Start

### Basic Load Balancer

```typescript
import { LoadBalancer } from 'proxymesh';

// Initialize with backend servers
const lb = new LoadBalancer([
  'http://server1.example.com:3000',
  'http://server2.example.com:3000',
  'http://server3.example.com:3000'
]);

// Get next server using round-robin
const target = lb.roundRobin();
console.log(`Routing to: ${target}`);
// Output: Routing to: http://server1.example.com:3000

// Or use least connections algorithm
const optimal = lb.leastConn();
console.log(`Best server: ${optimal}`);
```

### Health Monitoring

```typescript
import { HealthCheck } from 'proxymesh';

const healthMonitor = new HealthCheck();

// Check a single backend
const status = await healthMonitor.check('http://server1:3000');
console.log(status);
// Output: { healthy: true, latency: 10 }

// Check multiple backends
const backends = [
  'http://server1:3000',
  'http://server2:3000',
  'http://server3:3000'
];

for (const backend of backends) {
  const result = await healthMonitor.check(backend);
  console.log(`${backend}: ${result.healthy ? '✓ Healthy' : '✗ Unhealthy'} (${result.latency}ms)`);
}
```

### Request Routing

```typescript
import { Router } from 'proxymesh';

const router = new Router();

// Define route mappings
const routes = {
  '/api/users': 'http://users-service:3001',
  '/api/products': 'http://products-service:3002',
  '/api/orders': 'http://orders-service:3003',
  '/': 'http://static-service:3000'
};

// Route an incoming request
const path = '/api/users';
const destination = router.route(path, routes);
console.log(`Route ${path} → ${destination}`);
// Output: Route /api/users → http://users-service:3001

// Handle unmatched routes
const unknown = router.route('/unknown/path', routes);
console.log(`Unknown route: ${unknown}`);
// Output: Unknown route: /
```

### Complete Example

```typescript
import { LoadBalancer, HealthCheck, Router } from 'proxymesh';

class ProxyServer {
  private lb: LoadBalancer;
  private health: HealthCheck;
  private router: Router;

  constructor() {
    // Initialize load balancer with backend servers
    this.lb = new LoadBalancer([
      'http://backend1:3000',
      'http://backend2:3000',
      'http://backend3:3000'
    ]);

    // Initialize health checker
    this.health = new HealthCheck();

    // Initialize router
    this.router = new Router({
      '/api/v1': 'http://api-service:3001',
      '/static': 'http://cdn-service:3002',
      '/admin': 'http://admin-service:3003'
    });
  }

  async handleRequest(path: string): Promise<string> {
    // First, verify a backend is healthy
    let target = this.lb.roundRobin();
    const status = await this.health.check(target);

    if (!status.healthy) {
      // Fall back to another server
      target = this.lb.leastConn();
    }

    // Route to specific service if needed
    const route = this.router.route(path, {
      '/api/v1': target,
      '/static': 'http://cdn:3000',
      '/admin': 'http://admin:3000'
    });

    console.log(`Routing ${path} → ${route}`);
    return route;
  }
}

// Usage
const proxy = new ProxyServer();
proxy.handleRequest('/api/v1/users');
```

---

## API Reference

### LoadBalancer

The core class for distributing traffic across multiple backends.

#### Constructor

```typescript
new LoadBalancer(targets: string[], options?: LoadBalancerOptions)
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `targets` | `string[]` | Yes | Array of backend server URLs |
| `options` | `LoadBalancerOptions` | No | Configuration options |

**Options:**

```typescript
interface LoadBalancerOptions {
  algorithm?: 'roundRobin' | 'leastConn';
  timeout?: number;
  retries?: number;
}
```

#### Methods

##### `roundRobin()`

Returns the next server in the round-robin sequence.

```typescript
roundRobin(): string
```

**Returns:** The URL of the selected backend server.

**Example:**
```typescript
const target = lb.roundRobin();
// Returns: 'http://server1:3000'
```

##### `leastConn()`

Returns the server with the least active connections.

```typescript
leastConn(): string
```

**Returns:** The URL of the server with fewest connections.

**Example:**
```typescript
const target = lb.leastConn();
// Returns: 'http://server2:3000'
```

##### `addTarget(url: string)`

Adds a new backend server to the pool.

```typescript
addTarget(url: string): void
```

**Example:**
```typescript
lb.addTarget('http://new-server:3000');
```

##### `removeTarget(url: string)`

Removes a backend server from the pool.

```typescript
removeTarget(url: string): void
```

**Example:**
```typescript
lb.removeTarget('http://old-server:3000');
```

##### `getTargets()`

Returns all configured backend servers.

```typescript
getTargets(): string[]
```

**Example:**
```typescript
const servers = lb.getTargets();
// Returns: ['http://server1:3000', 'http://server2:3000']
```

---

### HealthCheck

Monitors the health of backend servers.

#### Constructor

```typescript
new HealthCheck(options?: HealthCheckOptions)
```

**Options:**

```typescript
interface HealthCheckOptions {
  interval?: number;      // Check interval in milliseconds
  timeout?: number;      // Request timeout in milliseconds
  threshold?: number;    // Number of failures before marking unhealthy
}
```

#### Methods

##### `check(target: string)`

Performs a health check on a single backend.

```typescript
check(target: string): Promise<HealthStatus>
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `target` | `string` | URL of the backend to check |

**Returns:** `Promise<HealthStatus>`

**HealthStatus:**

```typescript
interface HealthStatus {
  healthy: boolean;
  latency: number;
  timestamp: Date;
  error?: string;
}
```

**Example:**
```typescript
const status = await health.check('http://server1:3000');
console.log(status);
// {
//   healthy: true,
//   latency: 15,
//   timestamp: 2024-01-15T10:30:00Z
// }
```

##### `checkAll(targets: string[])`

Performs health checks on multiple backends.

```typescript
checkAll(targets: string[]): Promise<HealthStatus[]>
```

**Example:**
```typescript
const statuses = await health.checkAll([
  'http://server1:3000',
  'http://server2:3000'
]);
```

##### `startMonitoring(targets: string[], callback: (status: HealthStatus) => void)`

Starts continuous health monitoring.

```typescript
startMonitoring(
  targets: string[],
  callback: (status: HealthStatus) => void
): void
```

**Example:**
```typescript
health.startMonitoring(['http://server1:3000'], (status) => {
  if (!status.healthy) {
    console.error(`Server down: ${status.error}`);
  }
});
```

##### `stopMonitoring()`

Stops all health monitoring.

```typescript
stopMonitoring(): void
```

---

### Router

Handles path-based request routing.

#### Constructor

```typescript
new Router(routes?: Record<string, string>, options?: RouterOptions)
```

**Options:**

```typescript
interface RouterOptions {
  defaultRoute?: string;
  caseSensitive?: boolean;
}
```

#### Methods

##### `route(path: string, routes: Record<string, string>)`

Routes a request based on its path.

```typescript
route(path: string, routes: Record<string, string>): string
```

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | `string` | The request path to route |
| `routes` | `Record<string, string>` | Mapping of paths to backend URLs |

**Returns:** The matched backend URL or default route.

**Example:**
```typescript
const routes = {
  '/api/users': 'http://users:3001',
  '/api/products': 'http://products:3002',
  '/admin': 'http://admin:3003'
};

const target = router.route('/api/users', routes);
// Returns: 'http://users:3001'
```

##### `addRoute(path: string, target: string)`

Adds a new route mapping.

```typescript
addRoute(path: string, target: string): void
```

##### `removeRoute(path: string)`

Removes a route mapping.

```typescript
removeRoute(path: string): void
```

##### `getRoutes()`

Returns all configured routes.

```typescript
getRoutes(): Record<string, string>
```

---

## Examples

### Example 1: HTTP Proxy Server

```typescript
import http from 'http';
import { LoadBalancer, HealthCheck } from 'proxymesh';

const lb = new LoadBalancer([
  'http://localhost:3001',
  'http://localhost:3002',
  'http://localhost:3003'
]);

const health = new HealthCheck();

const server = http.createServer(async (req, res) => {
  try {
    const target = lb.roundRobin();
    const status = await health.check(target);

    if (!status.healthy) {
      res.writeHead(503);
      res.end('Service Unavailable');
      return;
    }

    console.log(`Forwarding to ${target}`);
    res.writeHead(200);
    res.end(`Handled by ${target}`);
  } catch (error) {
    res.writeHead(500);
    res.end('Internal Server Error');
  }
});

server.listen(8080, () => {
  console.log('Load balancer listening on port 8080');
});
```

### Example 2: Microservices Gateway

```typescript
import { Router, HealthCheck } from 'proxymesh';

class MicroservicesGateway {
  private router: Router;
  private health: HealthCheck;

  constructor() {
    this.router = new Router();
    this.health = new HealthCheck();
  }

  setupRoutes() {
    // User service routes
    this.router.addRoute('/api/users', 'http://user-service:3001');
    this.router.addRoute('/api/users/:id', 'http://user-service:3001');
    this.router.addRoute('/api/users/:id/profile', 'http://user-service:3001');

    // Order service routes
    this.router.addRoute('/api/orders', 'http://order-service:3002');
    this.router.addRoute('/api/orders/:id', 'http://order-service:3002');
    this.router.addRoute('/api/checkout', 'http://order-service:3002');

    // Product service routes
    this.router.addRoute('/api/products', 'http://product-service:3003');
    this.router.addRoute('/api/products/:id', 'http://product-service:3003');
    this.router.addRoute('/api/search', 'http://product-service:3003');

    // Static content
    this.router.addRoute('/static/*', 'http://cdn-service:3004');
    this.router.addRoute('/assets/*', 'http://cdn-service:3004');
  }

  async handleRequest(path: string): Promise<string> {
    const routes = this.router.getRoutes();
    return this.router.route(path, routes);
  }
}

const gateway = new MicroservicesGateway();
gateway.setupRoutes();

gateway.handleRequest('/api/users/123').then(console.log);
gateway.handleRequest('/api/orders').then(console.log);
gateway.handleRequest('/api/products/search').then(console.log);
```

### Example 3: Blue-Green Deployment

```typescript
import { LoadBalancer, HealthCheck } from 'proxymesh';

class BlueGreenDeployment {
  private blue: LoadBalancer;
  private green: LoadBalancer;
  private health: HealthCheck;
  private active: 'blue' | 'green' = 'blue';

  constructor() {
    this.blue = new LoadBalancer(['http://blue-1:3000', 'http://blue-2:3000']);
    this.green = new LoadBalancer(['http://green-1:3000', 'http://green-2:3000']);
    this.health = new HealthCheck();
  }

  async getActiveTarget(): Promise<string> {
    const lb = this.active === 'blue' ? this.blue : this.green;
    return lb.roundRobin();
  }

  async switch(): Promise<void> {
    const newEnv = this.active === 'blue' ? 'green' : 'blue';
    const newLb = newEnv === 'blue' ? this.blue : this.green;

    // Verify new environment health
    const targets = newLb.getTargets();
    for (const target of targets) {
      const status = await this.health.check(target);
      if (!status.healthy) {
        throw new Error(`Cannot switch: ${target} is unhealthy`);
      }
    }

    this.active = newEnv;
    console.log(`Switched to ${newEnv} environment`);
  }
}
```

---

## Configuration

### Environment Variables

ProxyMesh respects the following environment variables:

| Variable | Description | Default |
|----------|-------------|---------|
| `PROXY_TIMEOUT` | Request timeout in milliseconds | `5000` |
| `PROXY_RETRIES` | Number of retry attempts | `3` |
| `HEALTH_CHECK_INTERVAL` | Health check interval in ms | `30000` |

### Configuration File

Create a `proxymesh.config.js` file:

```javascript
export default {
  loadBalancer: {
    algorithm: 'roundRobin',
    timeout: 5000,
    retries: 3
  },
  healthCheck: {
    interval: 30000,
    timeout: 5000,
    threshold: 3
  },
  router: {
    caseSensitive: false,
    defaultRoute: 'http://fallback:3000'
  }
};
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Request                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                         Router                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  /api/users     → users-service:3001                │    │
│  │  /api/products  → products-service:3002             │    │
│  │  /api/orders    → orders-service:3003               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Server 1    │  │  Server 2    │  │  Server 3    │       │
│  │  (active)    │  │  (standby)  │  │  (standby)  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Health Monitor                          │
│  ✓ Connection check  ✓ Latency check  ✓ Status update       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Backend Servers                         │
└─────────────────────────────────────────────────────────────┘
```

---

## Best Practices

### 1. Health Check Configuration

```typescript
// Don't check too frequently
const health = new HealthCheck({
  interval: 30000,  // 30 seconds
  timeout: 5000,    // 5 second timeout
  threshold: 3      // Mark unhealthy after 3 failures
});
```

### 2. Load Balancer Sizing

- Configure 2-3x capacity for peak loads
- Use least connections for variable workloads
- Monitor server health and auto-scale

### 3. Error Handling

```typescript
try {
  const target = lb.roundRobin();
  const status = await health.check(target);
  
  if (!status.healthy) {
    // Fall back to alternative algorithm
    const fallback = lb.leastConn();
    // Handle fallback...
  }
} catch (error) {
  console.error('Load balancer error:', error);
}
```

---

## Troubleshooting

### Common Issues

**Issue: `ECONNREFUSED` errors**
- Verify backend servers are running
- Check firewall rules and network connectivity
- Ensure correct port numbers in configuration

**Issue: High latency**
- Increase health check timeout
- Reduce number of active backends
- Check network between load balancer and backends

**Issue: Uneven traffic distribution**
- Verify round-robin is cycling correctly
- Check for unhealthy backends affecting routing
- Ensure all backends have similar capacity

### Debug Mode

Enable verbose logging:

```typescript
const lb = new LoadBalancer(targets, { debug: true });
```

---

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

MIT License - see [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ for the Node.js community**

</div>
