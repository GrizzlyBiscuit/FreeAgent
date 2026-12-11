# Give copy-paste-ready commands

## Fill every value before you write the command

- Read the value from the file or record where it already lives before you draft the command.

- Ask the user for the value when no file or record holds it, and wait for the answer before you send the command.

- Use shell expansion that reads a secret from its file at run time when the command needs a secret, and never print the secret itself in the command or in the surrounding text.

- Name the file you read the value from beside the command when the user may need to check it later.

## Keep placeholders out of shell syntax

- Never write angle brackets around a value in a command, because the shell reads them as redirection and the pasted command fails.

- Never write a bare word like key or token where a real value belongs, because the user may paste it verbatim and the command will fail or run against the wrong value.

- Scan the finished command for any placeholder text before you send it, and fix every placeholder you find instead of sending the command with a warning to swap it out.

- Treat a paste error as a sign the command was not ready, and rewrite the command with the real value instead of repeating the placeholder in the correction.

## Present the command for copying

- Put the command alone in its own reply, with no surrounding text in that reply, so the user can copy just the command from a phone.

- Give one command per reply when the user pastes into a console, because a multi-line paste can join into one line and break.

- Give the command in the exact form the user will run it, with the working directory and any setup step already included in the command itself.

- Say what the command should do in a separate reply before or after the command reply, never inside the command reply.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- When a command needs several values the user does not have at hand, give a short script file instead of one long command, and let the user run the file.

- When the value changes often, read it from its file at run time instead of hard coding it into the command.

- When the user is on a phone, keep the command short enough to copy in one tap, and split a long task into two short commands.
