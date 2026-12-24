# DevContext

An AI-powered tool that helps developers understand unfamiliar GitHub repositories by exploring their actual source code.

Ask a question, get an answer grounded in the repository, and see exactly which files the model explored along the way.

**[Try the live demo](https://devcontext.amplify.app)**

## Why I built this

One piece of advice students constantly hear from engineers is to contribute to open source. What nobody really mentions is how much time you spend understanding a codebase before writing your first line of code.

Where is the entry point? How does authentication work? Which of these forty folders actually matters?

I experienced this myself while contributing to [lsf](https://github.com/BCStudentSoftwareDevTeam/lsf), a Flask application with thousands of commits. Much of my first few weeks was spent figuring out how everything fit together.

I built DevContext to be the tool I wish I had back then.

## How it works

Enter a public GitHub repository and ask a question. DevContext explores the repository, reads relevant files, and generates an answer with links to the original source code.

```text
React frontend (AWS Amplify)
        |
        v
Chat API (AWS Lambda)
        |
        v
OpenAI Responses API
        |
        v
MCP server (AWS Lambda)
        |
        v
GitHub API
```

The MCP server provides three tools:

| Tool | Description |
|---|---|
| `repo_structure` | Explore the repository's directory structure |
| `read_file` | Read the contents of a specific file |
| `search_code` | Search for keywords, functions, and identifiers |

OpenAI decides which tools to call based on the question. Follow-up questions retain context through the Responses API.

My favorite part is the transparency: instead of just receiving an AI-generated answer, you can see which tools were called and which files were explored to produce it.

## Tech Stack

- **Frontend:** React, Vite
- **Backend:** Node.js, AWS Lambda, API Gateway
- **AI:** OpenAI Responses API, Model Context Protocol (MCP)
- **Infrastructure:** AWS CDK
- **Hosting:** AWS Amplify
- **Integration:** GitHub REST API

## Project Structure

```text
devcontext/
├── frontend/      # React application
├── api-server/    # Chat Lambda and OpenAI integration
├── mcp-server/    # MCP tools and GitHub integration
└── infra/         # AWS infrastructure defined using CDK
```

## Running Locally

### Prerequisites

- Node.js 22 recommended
- AWS account and configured AWS CLI
- GitHub fine-grained personal access token with public-only access
- OpenAI API key

### 1. Set up the MCP server

```bash
cd mcp-server
npm install
```

Create `mcp-server/.env`:

```env
GITHUB_TOKEN=your_github_token
```

Optionally, test the MCP tools locally:

```bash
npx @modelcontextprotocol/inspector node --env-file=.env server.js
```

### 2. Configure the chat server

```bash
cd ../api-server
npm install
```

Generate a secure MCP authentication token:

```bash
node -p "require('node:crypto').randomBytes(32).toString('hex')"
```

Create `api-server/.env`:

```env
OPENAI_API_KEY=your_openai_key
OPENAI_MODEL=gpt-6-sol
MCP_AUTH_TOKEN=your_generated_token
```

### 3. Deploy the backend

```bash
cd ../infra
npm install
npx cdk bootstrap
npx cdk deploy
```

The deployment returns `ChatUrl` and `McpUrl`.

### 4. Start the frontend

```bash
cd ../frontend
npm install
```

Create `frontend/.env`:

```env
VITE_CHAT_URL=your_chat_lambda_url
```

Start the development server:

```bash
npm run dev
```

For production deployment, configure `VITE_CHAT_URL` in AWS Amplify and add the frontend's origin as `FRONTEND_URL` in `api-server/.env` before redeploying CDK.

## Security and Reliability

- Bearer token authentication protects the MCP endpoint.
- GitHub integration uses a token without private repository access.
- Input and output token limits help control API usage.
- OpenAI spending limits help prevent unexpected AI expenses.
- Repository listings, file contents, and search results are capped to manage context size.
- MCP tools return structured errors, allowing the model to recover from failed tool calls.

Keep `.env` files and generated `cdk.out/` files out of version control, as they may contain sensitive information.

## Future Improvements

- Rate limiting and abuse prevention for the public demo.
- Support for private repositories through individual GitHub authentication.
- Reading specific ranges of large files.
- Repository caching to reduce redundant GitHub API requests.