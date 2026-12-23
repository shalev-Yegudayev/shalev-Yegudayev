# Hi, I'm Shalev

I'm a backend engineer with 5+ years of experience building distributed systems in C#, Python and TypeScript for fintech and cybersecurity. I also build LLM features, including RAG pipelines and MCP tools.

**Languages:** C# · Python · TypeScript  
**Backend:** FastAPI · Node.js · RabbitMQ · Redis · PostgreSQL · Elasticsearch  
**Infrastructure:** Docker · Kubernetes · AWS (Certified Cloud Practitioner)

[Connect with me on LinkedIn](https://www.linkedin.com/in/shalev-yegudayev)

## Selected projects

### [OAuth broker](https://github.com/shalev-Yegudayev/oauth-broker)

A service that handles OAuth login on the server, so access tokens never reach the browser.

- Uses PKCE and single-flow state checks, and encrypts tokens before storing them in Redis
- Uses a Redis lock so parallel requests don't refresh the same token twice
- Keeps provider code behind one interface, with GitHub as the first implementation
- Backend CI runs linting and tests, and fails below 90% coverage

`Python` `FastAPI` `Redis` `React` `TypeScript` `Docker`

### [Vulnerability MCP server](https://github.com/shalev-Yegudayev/vulnerability-mcp-server)

An MCP server that lets AI clients query a vulnerability registry, plus a Gemini agent that answers questions in plain language.

- Offers six focused tools with validated inputs and paginated lists
- Builds in-memory indexes at startup, so tool calls don't read files
- Filters suspicious text before it reaches the model, to reduce prompt-injection risk
- Limits the size of tool results and the number of agent steps

`TypeScript` `Node.js` `MCP` `Zod` `Gemini` `Jest`
