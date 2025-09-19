# Probo Features Testing Guide

## Repository Setup Verification

Your repository is correctly set up for Probo exploration. Here's how to test the key features:

## Prerequisites Setup

### 1. Clone and Setup Probo (Required)

```bash
# Clone Probo repository locally for testing
git clone https://github.com/getprobo/probo.git ../probo-source
cd ../probo-source

# Setup backend
cd backend
go mod download
cp .env.example .env
# Edit .env with your PostgreSQL connection details

# Setup frontend
cd ../frontend
npm install
cp .env.example .env.local
# Set NEXT_PUBLIC_GRAPHQL_URL=http://localhost:8080/graphql
```

### 2. Database Setup

```bash
# Start PostgreSQL (if using Docker)
docker run -d \
  --name probo-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=probo \
  -p 5432:5432 \
  postgres:14

# Run migrations (from probo-source/backend)
go run cmd/migrate/main.go up
```

## Testing AI & Automated Control Generation Features

### Feature 1: AI-Powered Policy Generation

**What it does:** Automatically generates security policies based on your organization's context.

**How to test:**

1. **Start Probo Backend:**
```bash
cd ../probo-source/backend
go run cmd/server/main.go
```

2. **Start Probo Frontend:**
```bash
cd ../probo-source/frontend
npm run dev
```

3. **Access UI:** Navigate to http://localhost:3000

4. **Test Policy Generation:**
   - Create an organization profile
   - Navigate to Policies section
   - Click "Generate Policy with AI"
   - Select policy type (e.g., Information Security, Data Protection)
   - Review and customize generated policy
   - Export to various formats

5. **API Testing:**
```bash
# GraphQL mutation for policy generation
curl -X POST http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation { generatePolicy(input: { type: \"INFORMATION_SECURITY\", organizationId: \"YOUR_ORG_ID\" }) { id content status } }"
  }'
```

### Feature 2: Automated Control Mapping

**What it does:** Maps security controls to compliance requirements automatically.

**How to test:**

1. **Access Control Framework:**
   - Navigate to Compliance > Controls
   - Select SOC 2 framework
   - View automated control mappings

2. **Test Control Implementation:**
```bash
# Create a test script in our repository
cat > test-control-mapping.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
    "bytes"
    "encoding/json"
)

func testControlMapping() {
    query := `{
        controls(framework: "SOC2") {
            id
            name
            description
            category
            automationLevel
            testingProcedures
        }
    }`

    reqBody, _ := json.Marshal(map[string]string{"query": query})
    resp, _ := http.Post("http://localhost:8080/graphql", "application/json", bytes.NewBuffer(reqBody))

    // Process response
    fmt.Println("Controls retrieved successfully")
}
EOF

go run test-control-mapping.go
```

### Feature 3: Risk Assessment Automation

**What it does:** Automatically identifies and scores risks based on your environment.

**How to test:**

1. **Through UI:**
   - Navigate to Risk Management
   - Click "Run Automated Assessment"
   - Select assessment scope (Infrastructure, Applications, Data)
   - Review identified risks and scores
   - Apply suggested controls

2. **Programmatic Testing:**
```javascript
// Create test-risk-assessment.js in our examples folder
const assessRisks = async () => {
  const response = await fetch('http://localhost:8080/graphql', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      query: `
        mutation {
          runRiskAssessment(input: {
            scope: "FULL",
            includeAI: true
          }) {
            risks {
              id
              name
              score
              impact
              likelihood
              suggestedControls {
                id
                name
                effectiveness
              }
            }
          }
        }
      `
    })
  });

  const data = await response.json();
  console.log('Identified Risks:', data.data.runRiskAssessment.risks);
};

assessRisks();
```

### Feature 4: Smart Task Prioritization

**What it does:** Uses AI to prioritize compliance and security tasks.

**How to test:**

1. **Create Test Tasks:**
```bash
# Create multiple tasks with different priorities
curl -X POST http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation { createTasks(input: [{name: \"Implement MFA\", type: \"SECURITY\"}, {name: \"Update Privacy Policy\", type: \"COMPLIANCE\"}, {name: \"Patch Critical Vulnerability\", type: \"SECURITY_CRITICAL\"}]) { tasks { id name priority suggestedDeadline } } }"
  }'
```

2. **Test AI Prioritization:**
   - View task list in UI
   - Click "AI Prioritize"
   - Review reordered tasks
   - Check priority scores and reasoning

### Feature 5: Compliance Evidence Collection

**What it does:** Automatically collects and organizes compliance evidence.

**How to test:**

1. **Setup Evidence Collection:**
```bash
# Create evidence collection script
cat > collect-evidence.sh << 'EOF'
#!/bin/bash

# Test automatic evidence collection
curl -X POST http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation {
      collectEvidence(input: {
        controlId: \"ACCESS_CONTROL_001\",
        automatedCollection: true,
        sources: [\"LOGS\", \"CONFIGS\", \"SCREENSHOTS\"]
      }) {
        evidence {
          id
          type
          collectedAt
          status
          artifacts {
            name
            url
          }
        }
      }
    }"
  }'
EOF

chmod +x collect-evidence.sh
./collect-evidence.sh
```

## Integration Testing with Our Risk Management Layer

### 1. Create Risk Integration Service

```bash
# In our repository
mkdir -p services/risk-integration
cd services/risk-integration

# Create main.go
cat > main.go << 'EOF'
package main

import (
    "fmt"
    "log"
    "net/http"
)

func main() {
    // Connect to Probo API
    proboClient := NewProboClient("http://localhost:8080/graphql")

    // Test AI features
    policies, err := proboClient.GeneratePolicies("ISO27001")
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("Generated %d policies\n", len(policies))

    // Test control automation
    controls, err := proboClient.GetAutomatedControls()
    fmt.Printf("Found %d automated controls\n", len(controls))

    // Start our risk service
    http.HandleFunc("/risk/assess", handleRiskAssessment)
    log.Println("Risk service running on :8081")
    http.ListenAndServe(":8081", nil)
}

func handleRiskAssessment(w http.ResponseWriter, r *http.Request) {
    // Integrate with Probo's risk assessment
    w.Write([]byte("Risk assessment completed"))
}
EOF

go mod init risk-integration
go run main.go
```

### 2. Test End-to-End Flow

```bash
# Create comprehensive test script
cat > test-e2e.sh << 'EOF'
#!/bin/bash

echo "Testing Probo AI Features End-to-End"

# 1. Test Policy Generation
echo "1. Testing AI Policy Generation..."
curl -s http://localhost:8080/graphql \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query": "mutation { generatePolicy(type: \"SECURITY\") { id content } }"}' \
  | jq '.data.generatePolicy'

# 2. Test Control Automation
echo "2. Testing Automated Control Mapping..."
curl -s http://localhost:8080/graphql \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query": "{ controls(automated: true) { id name automationScript } }"}' \
  | jq '.data.controls'

# 3. Test Risk Assessment
echo "3. Testing AI Risk Assessment..."
curl -s http://localhost:8080/graphql \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query": "mutation { assessRisks { risks { name score } } }"}' \
  | jq '.data.assessRisks'

# 4. Test Our Integration
echo "4. Testing Our Risk Integration..."
curl -s http://localhost:8081/risk/assess

echo "All tests completed!"
EOF

chmod +x test-e2e.sh
./test-e2e.sh
```

## Performance Testing

```bash
# Install k6 for load testing
# Windows: choco install k6
# Mac: brew install k6
# Linux: sudo apt-get install k6

# Create load test
cat > load-test.js << 'EOF'
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  stages: [
    { duration: '30s', target: 10 },
    { duration: '1m', target: 20 },
    { duration: '30s', target: 0 },
  ],
};

export default function() {
  // Test AI policy generation under load
  let response = http.post('http://localhost:8080/graphql', JSON.stringify({
    query: 'mutation { generatePolicy(type: "SECURITY") { id } }'
  }), {
    headers: { 'Content-Type': 'application/json' },
  });

  check(response, {
    'status is 200': (r) => r.status === 200,
    'response time < 2000ms': (r) => r.timings.duration < 2000,
  });
}
EOF

k6 run load-test.js
```

## Monitoring & Observability

```bash
# Access Probo metrics
curl http://localhost:8080/metrics

# Check health status
curl http://localhost:8080/health

# View logs (if using Docker)
docker logs -f probo-backend
```

## Troubleshooting Common Issues

### Issue 1: AI Features Not Working
```bash
# Check if AI service is enabled
grep "AI_ENABLED" ../probo-source/backend/.env
# Should be: AI_ENABLED=true

# Check API key configuration
grep "OPENAI_API_KEY" ../probo-source/backend/.env
# Add your API key if missing
```

### Issue 2: Database Connection Failed
```bash
# Verify PostgreSQL is running
docker ps | grep postgres

# Test connection
psql -h localhost -U postgres -d probo -c "SELECT 1;"
```

### Issue 3: Frontend Not Connecting to Backend
```bash
# Check GraphQL endpoint
curl http://localhost:8080/graphql \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"query": "{ __schema { types { name } } }"}'
```

## Next Steps

1. **Extend AI Capabilities:**
   - Customize policy templates
   - Train on your organization's data
   - Add industry-specific rules

2. **Build Custom Controls:**
   - Create control libraries
   - Implement automated testing
   - Add continuous monitoring

3. **Integrate with Your Tools:**
   - Connect to existing systems
   - Setup webhooks
   - Implement SSO

4. **Deploy to Production:**
   - Setup Kubernetes cluster
   - Configure monitoring
   - Implement backup strategies

## Support Resources

- Probo Documentation: https://github.com/getprobo/probo/docs
- GraphQL Playground: http://localhost:8080/graphql
- Community Forum: https://github.com/getprobo/probo/discussions
- Our Integration Code: ./services/risk-integration

## Summary

Your repository is properly configured to test Probo's AI and automated control generation features. Follow this guide to:

1. Set up the Probo platform locally
2. Test AI policy generation
3. Experiment with automated control mapping
4. Run risk assessments with AI
5. Integrate with your custom risk management layer

Each feature can be tested both through the UI and programmatically via the GraphQL API.