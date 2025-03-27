# NetBox MCP Server

Welcome to the NetBox MCP Server documentation! This server implements the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) for NetBox, enabling AI language models to interact directly with your NetBox data.

## Quick Navigation

- [Installation Guide](Installation-Guide)
- [Configuration](Configuration)
- [Usage Examples](Usage-Examples)
- [API Reference](API-Reference)
- [Cursor AI Integration](Cursor-AI-Integration)
- [Development Guide](Development-Guide)
- [Troubleshooting](Troubleshooting)

## Overview

The NetBox MCP Server provides a bridge between Large Language Models (LLMs) and your NetBox instance, allowing natural language interactions with your network infrastructure data. It supports:

- Full read/write access to all core NetBox objects
- Global search functionality
- Detailed object retrieval
- Comprehensive filtering capabilities
- Create, update, and delete operations

## Key Features

1. **MCP Integration**
   - Seamless integration with MCP-compatible LLMs
   - Natural language queries for NetBox data
   - Structured data responses

2. **NetBox Object Support**
   - DCIM (Device and Infrastructure)
   - IPAM (IP Address Management)
   - Circuits
   - Virtualization
   - Tenancy
   - VPN
   - Wireless

3. **Security**
   - Configurable read-only or read-write API access
   - Token-based authentication
   - SSL verification support

## Getting Started

1. [Install the server](Installation-Guide)
2. [Configure your environment](Configuration)
3. [Try the example queries](Usage-Examples)

## Contributing

Contributions are welcome! Please see our [Development Guide](Development-Guide) for details on how to contribute to the project.

## License

This project is licensed under the Apache 2.0 license. See the [LICENSE](https://github.com/randygagnon/netbox-mcp-server/blob/main/LICENSE) file for details.
