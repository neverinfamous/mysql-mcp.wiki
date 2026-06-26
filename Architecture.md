# Architecture

For the complete architectural layout, logic flows, and module tree, please see the [`code-map.md`](https://github.com/neverinfamous/mysql-mcp/blob/main/test-server/code-map.md) file in the main repository.

The `mysql-mcp` project uses the Adaptive Instruction Architecture, where modular markdown files (`src/constants/server-instructions/*.md`) are compiled into a single build-time artifact, transmitting a slim pointer string to the client and exposing dynamic help via `mysql://help` resources.
