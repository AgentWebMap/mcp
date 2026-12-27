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
| Submit or refresh a site | `POST /v1/sites` | `register_domain` |

Start with a publisher name or a specific task. Open a returned source URL to check whether the information answers your question. Publisher pages are open on the web. Anonymous API and MCP discovery includes 100 distinct publishers per network per UTC day. A confirmed free account with a named integration includes 5,000 per day across its sessions and credentials. Live checking and owner management have separate access requirements.

Use `sources[].url` for citations and automated reads. When displaying a link someone can open, use `sources[].click_url` if present. If the resolver finds the requested publisher and returns an empty source list, open `read.llms_txt`, follow a relevant link and report any detail the publisher leaves unanswered.

## Submit or refresh a site

Sign in with a free account and [submit your domain](https://agentwebmap.com/submit). If the directory already has an entry, submit the same domain after updating your llms.txt. You can request a fresh crawl without verifying domain ownership. Anonymous searches read stored data and do not request a refresh.

- **API** — Send the domain to `POST /v1/sites` with an [integration key](https://agentwebmap.com/workspace/integrations) that has `tools:run` permission. For the deployment helper, store the key as the `AWM_API_KEY` secret in your deployment environment.
- **MCP** — Call `register_domain` with the same permission through an integration key or MCP sign-in.

| HTTP status | What to do |
|---|---|
| `202` | A crawl is queued. Allow time for the check to finish. |
| `200` | No new crawl was queued. Read `reason` and, if present, `retry_after`. Requests for the same domain share a ten-minute cooldown. |
| `401` | Check that you supplied a valid integration key. |
| `403` | Check the key’s `tools:run` permission and the error details. |

A queued crawl does not guarantee listing. The separate `POST /v1/sites/{domain}/recrawl` route is for verified owners. See [deployment instructions](https://agentwebmap.com/docs#submit) and the [owner guide](ownership.md).

[Full API guide](https://agentwebmap.com/docs) · [OpenAPI specification](../openapi.json) · [Access and error responses](https://agentwebmap.com/docs#limits) · [MCP setup](https://agentwebmap.com/docs#mcp)
