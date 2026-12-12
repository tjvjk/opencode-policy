# Opencode policy

OpenCode security plugin with:
- [Unsafe tool patterns](./src/policies/unsafe-tool-patterns.json)
- [Prompt injection patterns](./src/policies/prompt-injection-patterns.json)

You can review the full rule sets there and add or remove patterns to fit your workspace.

![Unsafe tool patterns](./assets/unsafe-tool-patterns.gif)
Unsafe tool patterns

![Prompt injection patterns](./assets/prompt-injection-patterns.gif)
Prompt injection patterns

The plugin replaces matching user messages with a refusal before sending chat, compaction, or title requests to the model. It doesn't change the stored conversation. It also checks known tool argument fields and rejects matches before execution. This is a pattern filter, not a replacement for OpenCode permissions or sandboxing.

Matches are recorded in `opencode-policy.log` in the plugin's installation directory (or sent to standard error if that directory isn't writable). The log records rule IDs and reasons, not the original prompts or arguments.

## Install on OpenCode 2

```bash
opencode plugin add opencode-policy
```

This adds the npm package to your global OpenCode config. To enable it for just one project, add it to that project's `opencode.json` or `opencode.jsonc` instead:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-policy"]
}
```

## Use a local checkout

In your global or project OpenCode config, replace the npm entry with the absolute path to the cloned directory. Keep the other entries in your `plugins` array.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/opencode-policy"]
}
```

## License

[MIT](./LICENSE)

## Thanks

Pattern research and source material were adapted in part from [`vakovalskii/topsha`](https://github.com/vakovalskii/topsha)
