# build-mcp

A Model Context Protocol (MCP) server in Java that lets AI assistants generate `.xlsx` test workbooks for the workbook-viewer-webapp.

Built while following the course **Building Custom MCP Servers for Quality Engineering** (instructor: Paul Turchinetz), part of the Ready for 2027 Special Challenge. It is based on the [workbook-generator](https://github.com/pturch/workbook-generator) library by Paul Turchinetz, used and modified under the Apache License 2.0 (see [LICENSE](LICENSE)).

## What the server provides

**Tools**

| Tool | What it does |
|---|---|
| `get_greeting` | Returns a greeting for a name |
| `generate_workbook` | Creates a workbook of sample data from column specifications |
| `list_workbooks` | Lists the generated workbooks |
| `clear_workbooks` | Deletes all generated workbooks |

**Resources**

| URI | Content |
|---|---|
| `workbook-tools://docs/column-types` | How each column type behaves |
| `workbook-tools://schema/column-spec` | JSON schema for a column |
| `workbook-tools://workbooks/{fileName}` | A generated workbook as CSV |
| `workbook-tools://dummy` | Placeholder for testing |

**Prompts:** `design_workbook` and `review_workbook`

## Requirements

- JDK 21 or later
- Maven 3.9 or later
- Node.js, only for the MCP Inspector

## Build and run

```bash
mvn package
mvn -q compile exec:java
```

The server communicates over stdio, so it waits for an MCP client to connect. Workbooks are saved in `generated-workbooks/`.

## Try it with the MCP Inspector

```bash
npx @modelcontextprotocol/inspector
```

Connect with transport `STDIO`, command `mvn` (`mvn.cmd` on Windows) and arguments `-q compile exec:java`.

## Use it from Claude Code

The included `.mcp.json` registers the server as `workbook-tools`. Open the project in Claude Code and run `/mcp`.

## Example

Arguments for `generate_workbook`:

```json
{
  "fileName": "orders.xlsx",
  "rowCount": 10,
  "columns": [
    { "header": "Order ID", "type": "integer", "min": 1000, "max": 9999 },
    { "header": "Amount", "type": "decimal", "min": 10, "max": 500 },
    { "header": "Status", "type": "choice", "options": ["Open", "Closed", "Pending"] }
  ]
}
```

Column types are `text`, `integer`, `decimal`, `date` and `choice`.
