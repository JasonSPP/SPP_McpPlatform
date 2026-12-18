# SPP MCP Platform

## Overview

A modular, extensible MCP platform built with C# and .NET,
designed to integrate Magento and Microsoft Dynamics GP.

## Architecture

The platform follows a microservices architecture:

- MCP Gateway: MCP protocol, tool registration and request routing.
- Magento Service: Product information retrieval and updates.
- GP Service: Product, inventory and pricing information.
- Authentication: User authentication and authorization.

## Technology Stack

- C#
- .NET 10
- ASP.NET Core
- Model Context Protocol (MCP)
- xUnit

## Security

Sensitive configuration, credentials, connection strings
and internal business data must not be committed to Git.

## Development Status

Under active development.