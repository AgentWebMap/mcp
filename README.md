<p align="center"><a href="https://agentwebmap.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://agentwebmap.com/logo-dark.svg?v=awm-20261022">
  <img src="https://agentwebmap.com/logo.svg?v=awm-20261022" alt="Agent Web Map" width="420">
</picture></a></p>

# Agent Web Map

Find websites that publish llms.txt, see what they offer, and follow the publisher’s original sources. Agent Web Map brings the same directory to people browsing the web and agents connected through its hosted API or MCP server.

[Browse the directory](https://agentwebmap.com/browse) · [Explore Connections](https://agentwebmap.com/explore) · [API and MCP guide](https://agentwebmap.com/docs)

<a id="add-it"></a>
<a id="mcp-tools"></a>

## Connect an agent

In your MCP client, add `https://agentwebmap.com/mcp` as a remote Streamable HTTP server. Try asking it to find a publisher’s documentation for a specific task and return the original page and its check date. For a service business, ask which services the publisher describes and where a visitor can learn more.

[MCP connection instructions](https://agentwebmap.com/docs#mcp) · [Discovery tasks](docs/task-examples.md)

<a id="use-the-json-api"></a>

## Use the API

The JSON API supports task discovery, publisher lookup, cached files and topic filters. Discovery reads can start anonymously. A free account with a named integration has a larger daily discovery allowance.

[API reference](docs/api.md) · [OpenAPI specification](openapi.json) · [Access limits](https://agentwebmap.com/docs#limits)

<a id="why-verify-your-website"></a>

## For publishers

Sign in with a free account and [submit your domain](https://agentwebmap.com/submit) to add a site or request a fresh crawl after updating your llms.txt. Neither request requires ownership verification. For [automated updates](docs/api.md#submit-or-refresh-a-site), use an integration key with `tools:run` permission.

Verify ownership to edit your agent-facing summary, review file health and see recorded discovery activity. Eligible verified websites appear in the public roster. The owner workspace shows recorded profile requests, hosted-file deliveries and outbound link clicks separately.

[Verify your website](https://agentwebmap.com/verify?from=github) · [Owner guide](docs/ownership.md) · [Verified websites](https://agentwebmap.com/llms-websites.txt)

<a id="a-workspace-for-people"></a>
<a id="access-and-source-quality"></a>

## Explore the directory

Read a publisher profile without signing in. The first 100 results of a directory or category view are open. Use search and filters to look across the directory, or sign in for deeper browsing. Connections lets you explore what different publishers put in their llms.txt files and open examples.

[Categories](docs/categories.md) · [Connections guide](docs/sections.md) · [Workspace](https://agentwebmap.com/workspace) · [Release notes](CHANGELOG.md)

[About Agent Web Map](https://agentwebmap.com/about) · [What is llms.txt?](https://agentwebmap.com/what-is-llms-txt) · [Contact](https://agentwebmap.com/contact)
