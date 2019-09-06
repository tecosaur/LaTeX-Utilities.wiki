# Live Snippets

Live Snippets are much like normal snippets, however, they can do a few more things, namely:
 - Include RegEx
 - Auto-activate
 - Be specific to Text/Maths LaTeX scopes

### Usage

This extension comes with a default set of snippets [liveSnippets.json](resources/liveSnippets.json), however they are disabled by default. To enable Live Snippets set `latex-utilities.liveReformat.enabled` to `true`.

### Customisation

You can customize the live snippets with the command "Edit Live Snippets File". Do note that this makes a copy of liveSnippets.json in your user config folder; this means that any changes to the default snippets file will no longer be propagated. To undo this simply delete that file.

### Schema

```ts
interface ISnippet {
    prefix: string // Escaped RegEx Test String
    body: string // Replacement Text. Use $1 for regex groups, and $$1 for tabstops
    description?: string // just for you
    priority?: number // affects order in which prefixes are tested
    triggerWhenComplete?: boolean // insta-complete. Off by default
    mode?: 'maths' | 'text' | 'any' // Specific LaTeX mode. 'any' by default
    noPlaceholders?: boolean // unless set, this is worked out from the presence of $$ in the body
}
```