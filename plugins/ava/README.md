# AVA Data Analysis

This plugin packages the `mcp-server-ava` stdio MCP server for AVA. It loads CSV, JSON, text, and supported local data files; inspects schemas and profiles; executes one read-only SQL statement at a time; and provides optional natural-language analysis and chart recommendations.

The local server runs in Claude Code and in Cowork sessions that run on your computer. Claude chat ignores local MCP servers by design. Node.js 22.13 or newer and `npx` are required. On first launch, `npx` downloads the exact `mcp-server-ava@0.1.3` and `@antv/ava@4.0.0` packages and their dependencies from the configured npm registry.

## Use it

Load inline data or explicitly provide a file path, then ask for a schema, profile, read-only SQL query, analysis, or chart. Loading another dataset replaces the current in-memory dataset. Query results are capped by the configurable row limit.

Deterministic loading, schema, profiling, and SQL tools need no API key. Model-backed analysis, translation, suggestion, and visualization tools use the optional API key, model, and OpenAI-compatible base URL configured for this plugin.

## Data handling

The MCP server keeps its current dataset in the local server process. SQL execution is read-only. When a model-backed tool is used, relevant prompts and data are sent to the configured OpenAI-compatible endpoint; without that configuration, those tools return a configuration error. Package installation also contacts the npm registry. The plugin does not include credentials or a separate remote MCP connector.
