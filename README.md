# Apigee-LLM-Proxy
This project exposes OpenAI and Google Gemini APIs securely through Apigee API Proxy. It handles authentication, path rewriting, and request forwarding so client apps can call LLMs with a simple, unified endpoint.
🚀 Features

Proxy for OpenAI Chat Completions API

Proxy for Google Gemini Generative API

API Key validation at Apigee

Path rewrite rules so clients don’t need to know the raw provider URLs

Secure forwarding of Authorization header

📂 Project Structure
/apiproxy
  /policies
    AssignMessage-Set-Upstream-OpenAI.xml
    AssignMessage-Set-Upstream-Gemini.xml
    Verify-API-Key.xml
  /proxies
    default.xml
  /targets
    default.xml
README.md   <-- you are here

🔑 Prerequisites

Google Cloud Project with Apigee X or Apigee Hybrid enabled.

OpenAI API Key – get from platform.openai.com
.

Gemini API Key – get from Google AI Studio
.

gcloud CLI
 installed and authenticated.

🛠️ Setup
1. Clone Repo
git clone https://github.com/your-username/llm-proxy-apigee.git
cd llm-proxy-apigee

2. Configure API Keys

Set environment variables (don’t hardcode keys in configs):

export OPENAI_API_KEY="your-openai-key"
export GEMINI_API_KEY="your-gemini-key"

3. Deploy Proxy
apigeecli apis create bundle -f ./apiproxy --name=llm-proxy
apigeecli apis deploy --name=llm-proxy --ovr --env=default

📡 Usage

After deployment, your Apigee endpoint looks like:

https://{your-org-env-host}/llm/{provider}


OpenAI → /llm/openai

Gemini → /llm/gemini

🔷 Call OpenAI via Apigee
curl -i -X POST "https://{your-host}/llm/openai" \
-H "x-api-key: $API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "model": "gpt-4o-mini",
  "messages": [{"role": "user", "content": "Hello from Apigee"}]
}'


✅ This is internally rewritten to:

https://api.openai.com/v1/chat/completions

🔶 Call Gemini via Apigee
curl -i -X POST "https://{your-host}/llm/gemini" \
-H "x-api-key: $API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "contents": [{"parts":[{"text":"Hello from Apigee"}]}]
}'


✅ This is internally rewritten to:

https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent

🔧 How It Works

AssignMessage Policies

Strip proxy paths (/llm/openai → /v1/chat/completions)

Add required Authorization: Bearer <API_KEY> headers

TargetEndpoint points to upstream provider (OpenAI/Gemini).

VerifyAPIKey ensures only valid Apigee consumers can access.

🧪 Testing

Test from Cloud Shell:

curl -i -X POST "$APIGEE_HOST/llm/openai" \
-H "x-api-key: $API_KEY" \
-H "Content-Type: application/json" \
-d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Test OpenAI"}]}'

curl -i -X POST "$APIGEE_HOST/llm/gemini" \
-H "x-api-key: $API_KEY" \
-H "Content-Type: application/json" \
-d '{"contents":[{"parts":[{"text":"Test Gemini"}]}]}'
