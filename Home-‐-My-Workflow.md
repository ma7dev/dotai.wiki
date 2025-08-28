Installation:
- [Claude](https://claude.ai/download)
- [Cursor](https://cursor.com/downloads)
- [Claude Code](https://github.com/anthropics/claude-code) - I like Native installation (`curl -fsSL claude.ai/install.sh | bash
` on MacOS)
- [Task Master](https://github.com/eyaltoledano/claude-task-master) - (`sudo npm install -g task-master-ai`)
- [Flashbacker](https://github.com/agentsea/flashbacker) - same thing as Claude Code (`curl -fsSL https://raw.githubusercontent.com/agentsea/flashbacker/main/scripts/install.sh | bash` on MacOS)

Setup:
- Make an account to `context7` and get API Key
- Add the following to `Cursor` by going to `Cursor Settings > MCP & Integrations > New MCP Server`:
```
{
    "mcpServers": {
        "perplexity": {
            "env": {
                "PERPLEXITY_API_KEY": "pplx-XXX",
                "PERPLEXITY_MODEL": "sonar"
            },
            "command": "uvx",
            "args": [
                "perplexity-mcp"
            ]
        },
        "context7": {
            "command": "npx",
            "args": [
                "-y",
                "@upstash/context7-mcp",
                "--api-key",
                "XXX"
            ]
        },
        "taskmaster-ai": {
            "type": "stdio",
            "command": "npx",
            "args": [
                "--yes",
                "--package=task-master-ai",
                "task-master-ai"
            ],
            "env": {
                "PERPLEXITY_API_KEY": "pplx-XXX",
                "OPENAI_API_KEY": "sk-XXX"
            }
        }
    }
}
```
- Add the following to `Claude Code` by editing `~/.claude.json`:
```
  "mcpServers": {
    "taskmaster-ai": {
      "command": "npx",
      "args": [
        "--yes",
        "--package=task-master-ai",
        "task-master-ai"
      ],
      "env": {
        "PERPLEXITY_API_KEY": "pplx-XXX",
        "OPENAI_API_KEY": "sk-XXX"
      }
    },
    "perplexity": {
      "command": "uvx",
      "args": [
        "perplexity-mcp"
      ],
      "env": {
        "PERPLEXITY_API_KEY": "pplx-XXX",
        "PERPLEXITY_MODEL": "sonar"
      }
    }
  },
```
Research:
- Tell `Claude` to do research about what you want to build using `Research` feature
- Tell `Claude` to make it simpler, explicit, and easy to follow
- Tell `Claude` to have it in phases

*Now, each phase will be fed to `Claude Code` until the project is completed*

Initialize the project:
- To setup `Flashbacker`, run `bash .claude/flashback/scripts/install-flashbacker.sh && source ~/.zshrc`
- Run `claude` to access `Claude Code`

Planning:
- Switch to `Opus 4.1` model by typing `/model` then pick `Opus 4.1`
- Generate the following documents:
    - app design document, type `/task:create-app-design` then add the copied content from `Claude`, so you should see something like this `/create-app-design [...]` then answer all of the questions (if any)
    - (optional) you can review the content with `Claude` by copying the content of `.taskmaster/docs/app-design-document.md` and paste into `Claude` and ask for a feedback
    - tech stack document, type `/task:create-tech-stack` then answer all of the questions (if any)
    - (optional) you can review the content with `Claude` by copying the content of `.taskmaster/docs/tech-stack.md` and paste into `Claude` and ask for a feedback
    - PRD document, type `/task:create-prd-interactive` then answer all of the questions (if any)
    - to-do list document, type `/task:parse-prd`. You can view the to-do list by doing any of the following:
        - typing `/task:list` in `claude`
        - starting a new terminal in the project directory and running `npx task-studio@latest` (it will display them on web)

Execution:
- Switch to `Sonnet 4.1` (unless you are dealing with a really complex project) by typing `/model` then pick `Sonnet 4.1`
- To start the next task, type `/task:next`
- Before moving on, ensure the changes are correct by viewing them through `Source Control: Changes` tab on `Cursor`
- If there is a bug or something you want to change, use `Cursor Agent` to do that because it will allow you to accept partial edits and have a more interactive session
    - Use `Cursor Agent` to debug your code, you can pick whatever model you prefer. I like `GPT5-fast` because it is fast and usually good 🚀 
    - Ask `Cursor Agent` to do what you want (ensure that you only use one chat)
    - Once you are done, ask `Cursor Agent` the following: `update @CLAUDE.md and @/.taskmaster based on the latest changes`
- ALWAYS GIT COMMIT BEFORE YOU MOVE ON TO THE NEXT TASK!!!
- To go to the next task, type `/task:next`
- If you want to add your own list of tasks, type `/task:update-task-interactive` then type what you want

Updating Plan:
- Once all of the tasks are done, switch to `Opus 4.1`, then update the following documents:
   - app design document, type `/task:update-app-design` and paste the next phase then answer all of the questions (if any)
   - tech stack document, type `/task:create-tech-stack` then answer all of the questions (if any)
   - PRD document, type `/task:create-prd-interactive` then answer all of the questions (if any)
   - to-do list document, type `/task:parse-prd`

