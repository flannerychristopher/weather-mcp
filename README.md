# Weather MCP Server

A practice project implementing a Model Context Protocol (MCP) server that provides weather data through the National Weather Service API. This project follows the [Anthropic MCP documentation](https://modelcontextprotocol.io/) and serves as a useful reference for building other MCP servers.

## Overview

This MCP server provides two main tools for weather information:
- **Weather Alerts**: Get active weather alerts for any US state
- **Weather Forecast**: Get detailed weather forecasts for specific coordinates

The server uses the National Weather Service (NWS) API, which provides free, reliable weather data for US locations.

## Features

- ✅ **State Weather Alerts**: Retrieve active weather alerts by state code
- ✅ **Location Forecasts**: Get detailed forecasts using latitude/longitude coordinates
- ✅ **Error Handling**: Robust error handling for API failures and invalid locations
- ✅ **TypeScript**: Full TypeScript implementation with proper type definitions
- ✅ **Zod Validation**: Input validation using Zod schemas

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd weather-mcp
```

2. Install dependencies:
```bash
npm install
```

3. Build the project:
```bash
npm run build
```

## Usage

### As an MCP Server

The server runs on stdio and can be integrated with MCP-compatible clients:

```bash
node /path/to/weather-mcp/build/index.js
```

### Available Tools

#### `get_alerts`
Get weather alerts for a specific state.

**Parameters:**
- `state` (string): Two-letter state code (e.g., "CA", "NY", "TX")

**Example:**
```json
{
  "name": "get_alerts",
  "arguments": {
    "state": "CA"
  }
}
```

#### `get_forecast`
Get weather forecast for specific coordinates.

**Parameters:**
- `latitude` (number): Latitude (-90 to 90)
- `longitude` (number): Longitude (-180 to 180)

**Example:**
```json
{
  "name": "get_forecast",
  "arguments": {
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}
```

## Development

### Scripts

- `npm run build`: Compile TypeScript to JavaScript
- `npm test`: Run tests (currently not implemented)

### Dependencies

- `@modelcontextprotocol/sdk`: Core MCP SDK
- `zod`: Schema validation library
- `typescript`: TypeScript compiler
- `@types/node`: Node.js type definitions

## Limitations

- Only supports US locations (NWS API limitation)
- Requires internet connection for API calls
- Rate limited by NWS API (though limits are generous)

## References

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [Anthropic MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [National Weather Service API](https://www.weather.gov/documentation/services-web-api)
- [Zod Documentation](https://zod.dev/)
