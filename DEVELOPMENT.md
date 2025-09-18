# Development Setup Guide

## Prerequisites

Before starting development, ensure you have the following installed:

### Required Software
- **Go**: Version 1.21 or higher
  - Download from: https://golang.org/dl/
  - Verify: `go version`

- **Node.js**: Version 22 or higher
  - Download from: https://nodejs.org/
  - Verify: `node --version`

- **Docker**: Latest stable version
  - Download from: https://www.docker.com/get-started
  - Verify: `docker --version`

- **PostgreSQL**: Version 14 or higher (for local development)
  - Or use Docker: `docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:14`

### Development Tools
- **Git**: For version control
- **VS Code** or **GoLand**: Recommended IDEs
- **Postman** or **GraphQL Playground**: For API testing

## Local Probo Setup

### 1. Clone Probo Repository
```bash
# Clone the official Probo repository for reference
git clone https://github.com/getprobo/probo.git probo-source
cd probo-source
```

### 2. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Install Go dependencies
go mod download

# Copy environment template
cp .env.example .env

# Update .env with your configuration
# Edit DATABASE_URL, JWT_SECRET, etc.

# Run database migrations
go run cmd/migrate/main.go up

# Start the backend server
go run cmd/server/main.go
```

### 3. Frontend Setup
```bash
# Navigate to frontend directory
cd frontend

# Install Node dependencies
npm install

# Copy environment template
cp .env.example .env.local

# Update .env.local with your configuration
# Set NEXT_PUBLIC_GRAPHQL_URL, etc.

# Start the development server
npm run dev
```

### 4. Docker Setup (Alternative)
```bash
# Using Docker Compose for full stack
docker-compose up -d

# Check running containers
docker ps

# View logs
docker-compose logs -f
```

## Our Integration Development

### Setting Up Our Risk Management Layer

1. **Create Integration Service**
```bash
# In our repository root
mkdir -p services/risk-integration
cd services/risk-integration

# Initialize Go module
go mod init github.com/yourusername/probo-risk-management-exploration/services/risk-integration

# Add Probo as dependency
go get github.com/getprobo/probo
```

2. **Frontend Extension**
```bash
# Create React app for our dashboard
npx create-react-app risk-dashboard --template typescript
cd risk-dashboard

# Install additional dependencies
npm install @apollo/client graphql
npm install recharts # For risk visualizations
npm install @mui/material # For UI components
```

### Development Workflow

1. **Start Probo Services**
   - Ensure Probo backend is running on port 8080
   - Ensure Probo frontend is running on port 3000

2. **Start Our Services**
   - Risk integration service on port 8081
   - Risk dashboard on port 3001

3. **Database Setup**
```sql
-- Additional tables for risk management
CREATE SCHEMA risk_management;

CREATE TABLE risk_management.risk_assessments (
    id UUID PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id),
    name VARCHAR(255),
    description TEXT,
    risk_score DECIMAL(3,2),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE risk_management.risk_controls (
    id UUID PRIMARY KEY,
    risk_id UUID REFERENCES risk_assessments(id),
    control_id UUID, -- References Probo's controls
    effectiveness DECIMAL(3,2),
    implemented BOOLEAN DEFAULT FALSE
);
```

## Testing Setup

### Unit Testing
```bash
# Go backend tests
go test ./... -v

# React frontend tests
npm test

# Integration tests
go test ./integration/... -v
```

### E2E Testing
```bash
# Install Playwright
npm install -D @playwright/test

# Run E2E tests
npx playwright test
```

## API Development

### GraphQL Schema Extension
```graphql
# Add to schema.graphql
type RiskAssessment {
  id: ID!
  name: String!
  description: String
  riskScore: Float!
  controls: [RiskControl!]!
  organization: Organization!
  createdAt: DateTime!
  updatedAt: DateTime!
}

type RiskControl {
  id: ID!
  risk: RiskAssessment!
  control: Control! # From Probo
  effectiveness: Float!
  implemented: Boolean!
}

extend type Query {
  riskAssessments(orgId: ID!): [RiskAssessment!]!
  riskAssessment(id: ID!): RiskAssessment
}

extend type Mutation {
  createRiskAssessment(input: RiskAssessmentInput!): RiskAssessment!
  updateRiskControl(id: ID!, effectiveness: Float!): RiskControl!
}
```

## Debugging

### Backend Debugging
```bash
# Enable debug logging
export DEBUG=true
go run cmd/server/main.go

# Use delve debugger
go install github.com/go-delve/delve/cmd/dlv@latest
dlv debug cmd/server/main.go
```

### Frontend Debugging
- Use React Developer Tools extension
- Enable source maps in webpack config
- Use Chrome DevTools for network inspection

## Performance Monitoring

### Metrics Collection
```bash
# Prometheus metrics endpoint
http://localhost:8080/metrics

# Grafana dashboards
http://localhost:3000/grafana
```

### Load Testing
```bash
# Install k6
brew install k6

# Run load tests
k6 run tests/load/scenario.js
```

## Deployment Preparation

### Building for Production
```bash
# Backend
CGO_ENABLED=0 GOOS=linux go build -o server cmd/server/main.go

# Frontend
npm run build

# Docker images
docker build -t risk-management-backend ./backend
docker build -t risk-management-frontend ./frontend
```

### Environment Variables
```bash
# Production variables (never commit these!)
DATABASE_URL=postgresql://user:pass@host:5432/dbname
JWT_SECRET=your-secret-key
ENCRYPTION_KEY=your-encryption-key
API_KEY=your-api-key
```

## Troubleshooting

### Common Issues

1. **Port Already in Use**
```bash
# Find process using port
lsof -i :8080
# Kill process
kill -9 <PID>
```

2. **Database Connection Issues**
- Check PostgreSQL is running
- Verify connection string
- Check firewall rules

3. **Module Dependencies**
```bash
# Clear Go module cache
go clean -modcache
# Re-download dependencies
go mod download
```

4. **Frontend Build Issues**
```bash
# Clear npm cache
npm cache clean --force
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

## Resources

- [Probo Documentation](https://github.com/getprobo/probo/docs)
- [Go Best Practices](https://golang.org/doc/effective_go)
- [React Best Practices](https://react.dev/learn)
- [GraphQL Best Practices](https://graphql.org/learn/best-practices/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)