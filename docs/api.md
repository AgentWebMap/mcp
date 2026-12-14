# Using the Agent Web Map API

The hosted JSON API starts at `https://agentwebmap.com/v1`. Connect MCP clients to `https://agentwebmap.com/mcp` using remote Streamable HTTP.

| Goal | HTTP request | MCP tool |
|---|---|---|
| Find source pages for a task | `GET /v1/resolve?q=…` | `resolve` |
| Look up a known publisher | `GET /v1/domain/{domain}` | `lookup_domain` |
| Read its stored llms.txt | `GET /v1/domain/{domain}/llms.txt` | `read_llms_txt` |
| Browse publishers | `GET /v1/domains` | `list_domains` |
| See the available subject filters | `GET /v1/categories` | `list_categories` |
| Explore headings in publisher files | `GET /v1/sections` | `list_sections` |

Start with a publisher name or a specific task. Open a returned source URL to check whether the information answers your question. Publisher pages are open on the web. Anonymous API and MCP discovery includes 100 distinct publishers per network per UTC day. A confirmed free account with a named integration includes 5,000 per day across its sessions and credentials. Live checking and owner management have separate access requirements.

Use `sources[].url` for citations and automated reads. When displaying a link someone can open, use `sources[].click_url` if present. If the resolver finds the requested publisher and returns an empty source list, open `read.llms_txt`, follow a relevant link and report any detail the publisher leaves unanswered.

[Full API guide](https://agentwebmap.com/docs) · [OpenAPI specification](../openapi.json) · [Access and error responses](https://agentwebmap.com/docs#limits) · [MCP setup](https://agentwebmap.com/docs#mcp)
