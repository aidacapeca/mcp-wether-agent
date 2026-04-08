# mcp-wether-agent
Pluralsight lab: MCP Server 

MCP is a standardized specification that allows AI models and agents to interact with external tools and services in a secure and predictable way.

Imagine an AI chatbot that needs to get the current weather. Instead of having weather-checking logic built into the AI model itself, it can use MCP to ask an external server:

"Do you have a tool for weather? (Discovery)

If the server says yes, the AI can then make a second request:

"Please execute your weather tool for the location 'San Francisco'" (Execution).

In this lab, you will build the server side of this interaction. You'll create a server that can advertise its tools and execute them when requested.