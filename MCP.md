Xplorer embeds an [MCP server](https://github.com/modelcontextprotocol) for ease of use and is easy to integrate with [any LLM or IDE that can talk to MCP servers](https://modelcontextprotocol.io/clients).

> [!NOTE]
> Starting the MCP server requires a paid subscription.

The following core capabilities are exposed:
* `xplorer_script` - let an LLM remote control Xplorer and do the hard work of creating chained flows with variables and dynamic requests
* `http_client` - a scriptable HTTP client that allows the LLM to make calls and re-try input parameters until they work.
* `api_spec_utilities` - able to read an OpenAPI or Swagger spec from the file-system or URL and work with it
* `http_mock_server` - (experimental) spin up a mock server on the fly and program it to handle state and dynamically respond to incoming HTTP requests

When you combine all the four above, you can get some very useful results. For example:

* upload a requirements document, make a logical sequence of HTTP calls and add them to Xplorer
* refer to an OpenAPI specification and ask the LLM to create HTTP calls and add them to Xplorer
* create a mock-server that replicates some functionality of an existing API
* make sure that authentication, and setting variables and dynamic request parameters works in Xplorer
* ask the LLM to explain the sequence currently open in Xplorer

