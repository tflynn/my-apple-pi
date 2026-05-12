my-apple-pi
===========

Anything to do with using pi agent framework on macos.

## Installation

### Install pi from pi.dev

https://pi.dev/

```
curl -fsSL https://pi.dev/install.sh | sh
```

### Add convenience environment variables

These enviromnent variables are a result of the current pi installation 
using homebrew.

They are tailored for zsh.

Add this to ~/.zsrhc or your equivalent AFTER installing pi.

```
export PI_INSTALL_BASE=$(dirname "$(dirname $(which pi))")
export PI_BIN="$PI_INSTALL_BASE/bin"
export PI_LIB="$PI_INSTALL_BASE/lib"
export PI_BASE=$(find $PI_LIB -type d -name pi-coding-agent)
export PI_DOCS=$PI_BASE/docs
export PI_EXAMPLES=$PI_BASE/examples
export PI_README=$PI_BASE/README.md
export PI_LOCAL=$HOME/.pi

function pi_env() {
    env | grep PI_
}

```
## Bootstrapping pi

Like any other good agent, pi needs access to an llm.

Create or update `'~/.pi/agents/models.json'` with a provider configuration
similar to this one.

```
{
  "providers": {
    "LMStudio": {
      "baseUrl": "http://127.0.0.1:1234/v1",
      "api": "openai-completions",
      "apiKey": "lmstdio",
      "models": [
        { "id": "qwen3.5-35b-a3b" }
      ]
    }
  }
}  
```
### Install MCP Support

```
pi install npm:pi-mcp-extension
```

