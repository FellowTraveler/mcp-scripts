# mcp-scripts

Portable shell scripts for managing MCP servers in [Claude Code](https://claude.ai/code).

Three commands:

| Command | Purpose |
|---------|---------|
| `mcpadd` | Add one or more MCP servers |
| `mcpremove` | Remove one or more MCP servers |
| `mcplist` | List all available server names |

## Install

Copy the scripts to anywhere on your `PATH` and make them executable:

```sh
git clone https://github.com/FellowTraveler/mcp-scripts.git
cd mcp-scripts
cp mcpadd mcplist mcpremove ~/bin/   # or /usr/local/bin/
chmod +x ~/bin/mcpadd ~/bin/mcplist ~/bin/mcpremove
```

Requires the [Claude Code CLI](https://claude.ai/code) to be installed.

## Usage

```sh
# List available servers
mcplist

# Add servers (default scope: local)
mcpadd Context7
mcpadd sequential-thinking fetch calculator

# Add at a specific scope
mcpadd --scope user brave-search
mcpadd repowise

# Remove servers
mcpremove fetch
mcpremove --scope user brave-search

# Remove all at local scope
mcpremove --all
```

## Available Servers

| Name | Notes |
|------|-------|
| `Context7` | Up-to-date library docs |
| `sequential-thinking` | Structured reasoning |
| `foundry-mcp-server` | Foundry/Anvil blockchain tools |
| `rust-docs` | Rust crate documentation (auto-cloned, requires Node) |
| `fetch` | HTTP fetch tool |
| `pdf-reader` | Read PDF files |
| `xcode` | Xcode project tools (auto-cloned, requires Node) |
| `perplexity-ask` | Perplexity search — requires `PERPLEXITY_API_KEY` |
| `calculator` | Basic calculator |
| `playwright` | Browser automation |
| `n8n` | n8n workflow automation — requires `N8N_API_KEY` |
| `brave-search` | Brave web search — requires `BRAVE_API_KEY` |
| `mindmap` | Generate mind maps |
| `puppeteer` | Configurable browser automation |
| `tree-sitter-mcp` | Code parsing via tree-sitter |
| `iterm-mcp` | iTerm2 terminal control (macOS) |
| `code-index` | Code indexing and search (requires `uv`) |
| `basic-memory` | Local knowledge base — requires `basic-memory` on `PATH` |
| `task-master-ai` | Task management — optional `MODEL`, `PERPLEXITY_MODEL`, `MAX_TOKENS`, `TEMPERATURE`, `DEFAULT_SUBTASKS`, `DEFAULT_PRIORITY` |
| `crypto-market-data` | Crypto.com market data (remote HTTP server) |
| `obsidian` | Obsidian vault access — needs the "Local REST API" Obsidian plugin; writes `OBSIDIAN_API_KEY/HOST/PORT` to `.env` |
| `neo4j-cypher` | Neo4j Cypher queries — writes `NEO4J_URI/USERNAME/PASSWORD/DATABASE` defaults to `.env` |
| `repowise` | Codebase intelligence, with its Claude Code and git hooks — project/local scope only |
| `cerebra-legal` | Legal reasoning (auto-cloned, requires Node) — project/local scope only |
| `us-legal` | Congress.gov, Federal Register, CourtListener (auto-cloned from a maintained fork, requires Node) — project/local scope only |
| `courtlistener` | Official [CourtListener](https://www.courtlistener.com/help/mcp) case law server (hosted) — sign in with a free CourtListener account via `/mcp`; project/local scope only |
| `vaquill` | [Vaquill](https://vaquill.ai/mcp) US federal and state statutes, regulations and court rules (hosted) — sign in via `/mcp`; pay-per-use credits; project/local scope only |

## LSP Plugins

These are Claude Code plugins (from the `claude-plugins-official` marketplace),
not MCP servers, but `mcpadd` / `mcpremove` handle them the same way and with
the same `--scope` rules.

| Name | Notes |
|------|-------|
| `rust-analyzer-lsp` | Rust language server — requires `rust-analyzer` on `PATH` (`rustup component add rust-analyzer`) |
| `clangd-lsp` | C/C++ language server — requires `clangd` on `PATH`; works best with a `compile_commands.json` |

```sh
mcpadd rust-analyzer-lsp
mcpadd --scope project clangd-lsp
mcpremove clangd-lsp
```

To install from a different marketplace, set `PLUGIN_MARKETPLACE`.

## Configuration

### Clone directory

Servers that have no published package are cloned and built automatically on
first use. They land in `$HOME/src/` by default. Override with:

```sh
export MCP_SRC_DIR="$HOME/your/preferred/dir"
```

Affected servers: `rust-docs`, `xcode`, `cerebra-legal`, `us-legal`

Clones are built with `npm install --ignore-scripts`, so a cloned package's
install hooks never run. Existing clones are not updated automatically; to
update one:

```sh
cd "$MCP_SRC_DIR/<repo>" && git pull --ff-only && npm install --ignore-scripts && npm run build
```

### API keys

Add to `~/.zshrc` or `~/.bashrc` as needed:

```sh
export PERPLEXITY_API_KEY="..."   # perplexity-ask
export BRAVE_API_KEY="..."        # brave-search
export N8N_API_KEY="..."          # n8n
export CONGRESS_API_KEY="..."     # us-legal (needed for get_recent_bills and other direct Congress.gov tools)
export COURT_LISTENER_API_KEY="..." # us-legal (needed for court-opinion search)
export GOVINFO_API_KEY="..."      # us-legal (optional; defaults to GovInfo's DEMO_KEY)
```

`mcpadd` stores a reference such as `${BRAVE_API_KEY}`, never the key itself,
so a `--scope project` `.mcp.json` is safe to commit. Claude Code fills in the
value from its environment each time it starts the server, so the variable
must be exported in the shell that launches `claude`.

### Puppeteer browser

By default puppeteer launches with `{"headless":false}` and uses your system
browser. To specify a browser:

```sh
export PUPPETEER_ARGS='{"executablePath":"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome","headless":false}'
mcpadd puppeteer
```

### Scopes

Claude Code supports three scopes: `local` (default), `user`, and `project`.

`repowise` goes at the scope given (default `local`); `user` is refused. On first
add it runs `repowise init --no-editor-setup`, which indexes the codebase (~25 min,
~$50 in LLM API costs) and writes nothing outside `.repowise/`: no global hooks, no
user-scope entry, no Claude Desktop entry. The server entry and every hook set
`REPOWISE_SKIP_EDITOR_SETUP=1`, so repowise never registers itself globally later
either. `mcpadd` then installs repowise's Claude Code hooks at the same scope
(`.claude/settings.local.json` for local, `.claude/settings.json` for project) and
git hooks that keep the index current (see `repowise-hooks`). Re-running
`mcpadd repowise` in an indexed repo brings an older setup up to date;
`mcpremove repowise` removes the server and both kinds of hooks. Avoid
`repowise doctor --repair` and `repowise agents add/refresh`: those write
user-scope and Claude Desktop config regardless.

`cerebra-legal`, `us-legal`, `courtlistener` and `vaquill` are restricted to `project` or `local` scope.

**Vaquill credits:** 1 credit = $0.01. Resolving a citation costs 2 credits; a
statute search costs 4 credits, plus about 6 per result if full text is requested.
New accounts have received free starter credits on sign-in (1,000 credits in our
case, valid for three months). Buy more on the vaquill.ai website (minimum 500
credits, $5); signing in through /mcp does not offer a purchase. Checking the
balance (`get_credit_balance`) and prices (`get_pricing`) is free. Rate limits:
30 calls a minute, 500 an hour, 1,000 a day.

`courtlistener` and `vaquill` are hosted servers that use sign-in (OAuth), so
no key is stored anywhere: after `mcpadd`, run `/mcp` in Claude Code, pick the
server and sign in once.
