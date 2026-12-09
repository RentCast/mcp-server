# RentCast API MCP Server

This repository contains setup instructions for connecting to the official RentCast API Model Context Protocol (MCP) server.

The RentCast MCP server gives AI assistants and code editors access to US property records, owner details, home value and rent estimates, comparable properties, sale and rental listings, and local market data through the [RentCast API](https://developers.rentcast.io).

You can use it to find answers in our documentation, explore API endpoints, write integration code, and retrieve live property data.

## Connecting To Our MCP Server

Add a remote MCP server to your AI agent or tool using the following connection settings:

- **Server URL:** `https://developers.rentcast.io/mcp`
- **Transport:** Streamable HTTP

You can search our documentation and inspect API endpoints without an API key. To access live property data, create a RentCast account, select an API plan, and generate an API key from your [API dashboard](https://app.rentcast.io/app/api).

Send your API key in the `X-Api-Key` header when configuring the connection. Successful API requests made through the MCP server will count toward your API plan usage and billing.

### Configuration Example

For clients that use the `mcpServers` configuration format, such as VS Code and JetBrains IDEs, the configuration will look like this:

```json
{
  "mcpServers": {
    "rentcast": {
      "url": "https://developers.rentcast.io/mcp",
      "headers": {
        "X-Api-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

Replace `YOUR_API_KEY` with your RentCast API key, or omit the `headers` object if you only need documentation access. Store your key in your tool's private settings or credential manager and keep it out of source control.

Note that exact configuration formats may vary by client. Our [MCP setup guide](https://developers.rentcast.io/reference/ai-tools#mcp-server) includes instructions and examples for ChatGPT, Claude, VS Code, JetBrains, and other tools.

## Example Prompts

Once connected, start a chat with your AI assistant and try the following prompts:

- Which RentCast endpoint should I use to look up property records by address?
- What query parameters can I use to filter sale listings?
- Write a Node.js example that searches rental listings in Austin, TX

With an API key configured, you can also ask your AI assistant to retrieve live data:

- Estimate the monthly rent for [full property address] and show comparable properties
- Get the latest sale and rental market statistics for ZIP code 78701

## Documentation And Support

Visit our [API documentation](https://developers.rentcast.io) for endpoint references, data coverage, and integration guides. If you need help, contact us through the live chat on our developer portal or email [support@rentcast.io](mailto:support@rentcast.io).
