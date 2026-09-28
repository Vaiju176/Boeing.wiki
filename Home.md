What Task 2 Actually Is

Task 2 is NOT:

Plain Text
AgentCore Runtime
Show more lines

Task 2 is:

Plain Text
Can an Agent call tools and get data?
 
Show more lines

The team discussed creating mock APIs for S4/Ariba and using them with MCP and AgentCore locally before wiring real integrations.

Final Future Architecture
Plain Text
Email
↓
 
Step Function
 
↓
 
Payment Investigation Agent
(AgentCore Runtime)
 
↓
 
MCP
 
↓
 
S4 Tool
 
↓
 
Mock API
 
↓
 
Response
 
↓
 
Agent
 
↓
 
Next Tool
 
↓
 
Result
Show more lines
But Right Now...

You don't have the APIs yet.

So you can prepare:

Folder Structure
Plain Text
Boeing/
 
├── stage1_email_ingestion/
 
├── agents/
│
│ └── payment_agent/
│
│ ├── agent.py
│
│ ├── prompt.py
│
│ ├── tools.py
│
│ └── test_agent.py
│
├── mcp/
│
│ ├── client.py
│
│ ├── server.py
│
│ └── tool_registry.py
│
└── tests/
Show more lines
Prompt

Create:

Python
PAYMENT_AGENT_PROMPT = """
 
You are the Payment Investigation Agent.
 
Responsibilities:
 
1. Get S4 Invoice ID
2. Check payment status
3. Get transaction details
4. Get due date
5. Investigate supplier blocks
 
Use tools only.
 
Never invent facts.
 
Always use tool output
as next tool input.
 
"""
Show more lines
Tool Contracts

Even before APIs arrive.

Create:

Python
def get_s4_invoice(
supplier_invoice_id
):
pass
 
def get_payment_status(
s4_invoice_id
):
pass
 
def get_transaction_id(
s4_invoice_id
):
pass
 
def get_due_date(
s4_invoice_id
):
pass
Show more lines
Agent

Create:

Python
from strands import Agent
 
payment_agent = Agent(
 
system_prompt=
PAYMENT_AGENT_PROMPT,
 
tools=[
get_s4_invoice,
get_payment_status,
get_transaction_id,
get_due_date
]
)
Show more lines
MCP Layer

Create:

Python
TOOLS = {
 
"get_s4_invoice":
None,
 
"get_payment_status":
None,
 
"get_transaction_id":
None,
 
"get_due_date":
None
}
Show more lines

Later these get registered.

What Happens When Mock APIs Arrive

Suppose teammate sends:

JSON
Input
 
{
"supplier_invoice_id":
"INV1234"
}
Show more lines

Output

JSON
{
"s4_invoice_id":
"5100098765"
}
Show more lines

You plug it here:

Python
def get_s4_invoice(
supplier_invoice_id
):
 
response = requests.post(
...
)
 
return response.json()
Show more lines

Done.

AgentCore Runtime

After the above works:

Plain Text
AWS
 
↓
 
Amazon Bedrock
 
↓
 
AgentCore Runtime
 
↓
 
Create Runtime
Show more lines

Then deploy:

Plain Text
agent.py
 
prompt.py
 
tools.py
Show more lines

directly.

The Runtime hosts the agent; MCP tools are discovered and invoked separately through MCP/Gateway.

Your Actual Task Tomorrow

Do NOT wait for APIs.

Build:

Plain Text
payment_agent/
 
agent.py
 
prompt.py
 
tools.py
 
mcp/
 
tool_registry.py
 
client.py
Show more lines

Push to GitHub.

When APIs arrive:

Plain Text
Replace pass
↓
Real API Calls
 
Show more lines

and you're done.

If I Were You

Tomorrow morning:

Plain Text
Task 2 Milestone 1
 
✅ Agent Folder
✅ Prompt
✅ Tool Contracts
✅ MCP Skeleton
✅ GitHub Push
Show more lines

Then you're not blocked by the API dependency anymore
