# Information Gathered to Run Local AI Coding Assistant

## Overview

The proposition is to combine [Pi](https://pi.dev) with
[Ollama](https://ollama.com) or
[Strata](https://github.com/Niko1221/Strata).

## Warnings

It is recommended to run this in a docker container because Pi have
read and write accesses to your files.  Alternatively, you can also
use the [Permission System](#install-permission-system) or
[Sandbox](https://pi.dev/packages/pi-sandbox).

## Prerequsites

You may want to check if the given installation commands below are up
to date before running them.

1. Install [Node.js](https://nodejs.org).  It is highly recommended to
   use [NVM](https://www.nvmnode.com/).  The command should be
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash
   nvm install 24   # you may need to source .bashrc or such
   ```
2. Install [Ollama](https://ollama.com/). The command should be
   ```bash
   curl -fsSL https://ollama.com/install.sh | sh
   ```
3. Optionally install [Strata](https://github.com/Niko1221/Strata).
   The command should be
   ```bash
   curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
   ```

## Usage

Simply launch Pi via Ollama from your project folder (the program you
wish to be assisted for).

```
ollama launch pi
```

This will install Pi the first time.  Then will ask you to select a
model (`qwen3.6` seems to be the popular choice) and download it.

After that you can also launch Pi by typing

```
pi
```

under your project folder.

## Configure Pi

### Connect to other models

Pi allows you to use any model (local or remote) supporting the OpenAI
API, not just Ollama.  To do that add the following

```json
    "PROVIDER_NAME": {
      "api": "openai-completions",
      "apiKey": "API_KEY",
      "baseUrl": "PROVIDER_URL/v1",
      "models": [
        {
          "_launch": true,
          "contextWindow": CONTEXT_WINDOW_SIZE,
          "id": "MODEL",
          "input": [
            "text"
          ],
          "reasoning": true
        }
      ]
    },
```

under the `providers` field of `.pi/agent/models.json`.

Once under Pi, you should be able to select such model(s) with the
`/model` command.

Note that if you have an account to a vendor it is often enough to
configure `.pi/agent/auth.json` as such

```json
{
  "VENDOR": {
    "type": "api_key",
    "key": "API_KEY"
  }
}
```

### Connect to Strata

See the Pi Strata extension below.

### Extensions

Pi offers vast collection of [extensions](https://pi.dev/packages).

#### List installed extensions

To list extensions installed on your system, type

```bash
pi list
```

You should have at least one, web search, installed by Ollama.

#### Install extension

To install an extension, type

```bash
pi install EXTENSION
```

Extensions I find useful are:

- [pi-cwd](https://pi.dev/packages/@harms-haus/pi-cwd)
- [pi-stop](https://pi.dev/packages/pi-stop)
- [pi-sandbox](https://pi.dev/packages/pi-sandbox)
- [pi-permission-system](https://pi.dev/packages/pi-permission-system),
  see below for more information about its installation.
- [pi-strata](https://pi.dev/packages/pi-strata)

#### Install Sandbox

```bash
pi install npm:pi-sandbox
```

#### Install permission system

To keep Pi from modifying or writing files, or running software
without restraint on your system, you may want to install the
[Permission System](https://pi.dev/packages/pi-permission-system)
extension.

For that, run the following command

```bash
pi install npm:pi-permission-system
```

Then you may copy/paste the following

```jsonc
{
  "defaultPolicy": {
    "tools": "ask",
    "bash": "ask",
    "mcp": "ask",
    "skills": "ask",
    "special": "ask"
  },
  "tools": {
    "read": "allow",
    "grep": "allow",
    "find": "allow",
    "ls": "allow",
    "write": "ask",
    "edit": "ask"
  },
  "bash": {
    "*": "ask",
    "ls": "allow",
    "ls *": "allow",
    "wc": "allow",
    "wc *": "allow",
    "head": "allow",
    "head *": "allow",
    "tail": "allow",
    "tail *": "allow",
    "sort": "allow",
    "sort *": "allow",
    "pwd": "allow",
    "git status": "allow",
    "git diff": "allow"
  }
}
```

in `.pi/agent/pi-permissions.jsonc`.

Feel free to modify the permissions as you see fit.

#### Install Pi Strata

```bash
pi install npm:pi-strata
```

Then launch Strata

```
strata launch
```

The first time to may take quite a while to setup.  The subsequent
times it will take less time but still make sure to wait that Strata
is completely launched.  Then after launch Pi under the directory of
interest

```
pi
```

Then inside Pi, type the command

```
/login
```

Select `Sign in with an API key` (even though you do not need any),
then in a long list of provider select `Strata`, then press enter
twice to keep the default endpoint and API key.

After that your Strata model should be available with

```
/model
```

## Use Pi as MCP client

You can easily connect to MCP servers with Pi.

### Connect to Ardour's MCP server

To connect to the [Ardour](https://ardour.org/) MCP server type in a
terminal the following command under the folder of the project you
wish to work on while connecting (this allows only to enable the MCP
client while working on this project):

```bash
pi mcp add ardour_http --local --url http://127.0.0.1:4820/mcp
```

To see [Ardour's MCP
server](https://manual.ardour.org/using-control-surfaces/mcp-http/)
for the instructions to start the MCP server on Ardour's side.

### Connect to Blender's MCP server

To connect to Blender follow the instructions provided [here](https://www.blender.org/lab/mcp-server/), which are summed up below:

1. Install the [MCP blender extension](https://www.blender.org/lab/mcp-server/).
2. Build the [Blender MCP Server](https://projects.blender.org/lab/blender_mcp).
3. Under the project folder you wish to connect Pi to Blender, add the following file `MY_PROJECT/.pi/mcp.json` with content

```json
{
  "mcpServers": {
    "blender": {
      "command": "BLENDER_MCP_SERVER_PATH/mcp/.venv/bin/blender-mcp",
      "args": [],
      "env": {
        "BLENDER_MCP_HOST": "localhost",
        "BLENDER_MCP_PORT": "9876"
      }
    }
  }
}
```

where `BLENDER_MCP_SERVER_PATH` is the absolute path where
`blender_mcp` has been built.

### Connect to Inkscape's MCP server

Add the following file `MY_PROJECT/.pi/mcp.json` with content

```json
{
  "$schema": "https://pi.dev/schemas/mcp.schema.json",
  "mcpServers": {
    "inkscape": {
      "command": "UVX_PATH/uvx",
      "args": ["inkscape_mcp"],
      "env": {
        "INKSCAPE_BIN": "/usr/bin/inkscape"
      },
      "description": "Drive Inkscape: edit/inspect/export SVG headlessly via the Inkscape CLI, or live-edit the document open in a running Inkscape window over D-Bus."
    }
  }
}
```

where `UVX_PATH` is the absolute path where `uvx` is installed.

If it does not work you may need to install `libgirepository-2.0-dev`,
on debian:

```bash
sudo apt install libgirepository-2.0-dev
```

## Emacs Integration

The terminal interface of Pi is fine but for a tigher integration with
my developing environment, I use [Pilish](https://pilish.dev/) mode
for Emacs.

## Troubleshooting

### Pi keeps asking permissions on things that are allowed.

TODO

### Model stopped because it reached the maximum output token limit

If you encounter the following error

```
Error: Model stopped because it reached the maximum output token limit. The response may be incomplete.
```

you are supposed to increase `num_predict`, for that you are supposed
to add `"num_predict": MAXTOKEN` next to `"id": "qwen3.6:latest"` in
file `models.json` under `HOME_FOLDER/.pi/agent` directory.  But it
does not seem to work...
