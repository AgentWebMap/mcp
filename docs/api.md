# Using the Agent Web Map API

The hosted JSON API starts at `https://agentwebmap.com/v1`. Connect MCP clients to `https://agentwebmap.com/mcp` using remote Streamable HTTP.

| Goal | HTTP request | MCP tool |
|---|---|---|
| Find source pages for a task | `GET /v1/resolve?q=…` | `resolve` |
| Preview a keyword search | `GET /v1/search/preview?q=…` | `search_index_preview` |
| Look up a known publisher | `GET /v1/domain/{domain}` | `lookup_domain` |
| Read its stored llms.txt | `GET /v1/domain/{domain}/llms.txt` | `read_llms_txt` |
| Browse publishers | `GET /v1/domains` | `list_domains` |
| See the available subject filters | `GET /v1/categories` | `list_categories` |
| Explore headings in publisher files | `GET /v1/sections` | `list_sections` |
| Submit or refresh a site | `POST /v1/sites` | `register_domain` |

Start with a publisher name or a specific task. Open a returned source URL to check whether the information answers your question. Publisher pages are open on the web. Anonymous API and MCP discovery includes 100 distinct publishers per network per UTC day. A confirmed free account with a named integration includes 5,000 per day across its sessions and credentials. Signed-in website browsing beyond the first 100 results uses a separate allowance of 5,000 distinct publishers per UTC day.

Use `discovery:read` for registered discovery. Live file checks, generation, website audits, MCP endpoint checks, submissions and domain verification checks require `tools:run`. Pasted-text validation works anonymously. The [tool list](https://agentwebmap.com/docs#mcp) shows the required access for each operation.

Use `sources[].url` for citations and automated reads. When displaying a link someone can open, use `sources[].click_url` if present. If the resolver finds the requested publisher and returns an empty source list, open `read.llms_txt`, follow a relevant link and report any detail the publisher leaves unanswered.

## Submit or refresh a site

Sign in with a free account and [submit your domain](https://agentwebmap.com/submit). If the directory already has an entry, submit the same domain after updating your llms.txt. You can request a fresh crawl without verifying your website. Anonymous searches read stored data and do not request a refresh.

- **API** — Send the domain to `POST /v1/sites` with an [integration key](https://agentwebmap.com/workspace/integrations) that has `tools:run` permission. For the deployment helper, store the key as the `AWM_API_KEY` secret in your deployment environment.
- **MCP** — Call `register_domain` with the same permission through an integration key or MCP sign-in.

| HTTP status | What to do |
|---|---|
| `202` | A crawl is queued. If `reason` is `already_queued`, the request shares a pending crawl. Wait for that check to finish. |
| `200` | No new crawl was queued. For `recently_requested`, wait for the number of seconds in `retry_after`. Rechecks share a ten-minute cooldown per domain. |
| `401` | Check that you supplied a valid integration key. |
| `403` | Check the key’s `tools:run` permission and the error details. |

A queued crawl does not guarantee listing. Track its status in [Your websites](https://agentwebmap.com/workspace/websites). See [deployment instructions](https://agentwebmap.com/docs#submit) and the [verification guide](ownership.md).

## Owner rechecks

For a routine file update, use `POST /v1/sites` as described above. For a verified owner's immediate recheck through `POST /v1/sites/{domain}/recrawl`, send the domain owner key as the bearer credential in `Authorization` and a separate `tools:run` integration key in `X-AgentWebMap-Key`. In MCP, `recrawl_site` requires the owner key argument and a `tools:run` connection. Keep keys out of prompts and URLs.

The owner recheck is limited to once every ten minutes. On `503`, check the error and retry instructions before trying again. [Owner API details](https://agentwebmap.com/docs#manage)

[Full API guide](https://agentwebmap.com/docs) · [OpenAPI specification](../openapi.json) · [Access and error responses](https://agentwebmap.com/docs#limits) · [MCP setup](https://agentwebmap.com/docs#mcp)
