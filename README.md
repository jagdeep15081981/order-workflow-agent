Order Workflow Agent (Spring Boot + Spring AI)
A runnable demonstration of a deterministic order workflow with an AI intent-extraction step and a persisted human-approval checkpoint.

Requirements
Java 21
Maven 3.9+
An OpenAI API key
Run
Windows PowerShell:

$env:OPENAI_API_KEY="your-api-key"
./mvnw spring-boot:run
If you do not have Maven Wrapper installed, run mvn spring-boot:run.

Start a workflow
curl -X POST http://localhost:8080/api/workflows \
  -H "Content-Type: application/json" \
  -d '{"request":"Upgrade customer CUST-101 to 1 Gbps and waive the installation charge."}'
The AI extracts CUST-101, 1000, and installationWaiverRequested=true. The Java business rules calculate the price and put the workflow into WAITING_APPROVAL because the requested waiver is greater than INR 500.

Inspect workflow
curl http://localhost:8080/api/workflows/1
Approve
curl -X POST http://localhost:8080/api/workflows/1/decision \
  -H "Content-Type: application/json" \
  -d '{"approved":true,"reviewer":"manager@example.com","comment":"Approved for retention."}'
Reject
curl -X POST http://localhost:8080/api/workflows/1/decision \
  -H "Content-Type: application/json" \
  -d '{"approved":false,"reviewer":"manager@example.com","comment":"Outside retention budget."}'
Demo business data
Only customer CUST-101 is seeded as eligible.
Supported upgrade speeds: 500 Mbps and 1000 Mbps.
Monthly prices: INR 999 and INR 1499.
Installation fee: INR 2000.
Waivers greater than INR 500 require approval.
This is a learning sample, not a production order platform. Before production, add authentication/authorization, reviewer identity from the security context (not request JSON), immutable audit history, approval expiry/escalation, optimistic-lock conflict handling, transactional outbox/event delivery, retry policies, and integration with actual catalog/pricing/order services. Keep external LLM calls outside long database transactions.
