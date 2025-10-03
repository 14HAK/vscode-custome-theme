# monokai-custom README

## Working with Markdown

You can author your README using Visual Studio Code. Here are some useful editor keyboard shortcuts:

- Split the editor (`Cmd+\` on macOS or `Ctrl+\` on Windows and Linux).
- Toggle preview (`Shift+Cmd+V` on macOS or `Shift+Ctrl+V` on Windows and Linux).
- Press `Ctrl+Space` (Windows, Linux, macOS) to see a list of Markdown snippets.

## For more information

- [Visual Studio Code's Markdown Support](http://code.visualstudio.com/docs/languages/markdown)
- [Markdown Syntax Reference](https://help.github.com/articles/markdown-basics/)

**Enjoy!**

## WorkPlace Steps:

1. theme name, id, label need to be same same.
2. path need to be correct.
3. $$: npm install -g yo generator-code
4. $$: yo code

```
? What type of extension do you want to create? → Choose: New Color Theme
? Do you want to import or convert an existing TextMate color theme? → No (we’ll create JSON)
? What’s the name of your extension? → e.g., MonokaiProCustom
? What’s the identifier (package name)? → e.g., monokai-pro-custom
? What’s the description? → e.g., A custom Monokai Pro Machine theme
? Initialize a git repository? → up to you
? Which package manager? → npm or yarn
```

5. $$: npm install -g @vscode/vsce
6. $$: vsce package //or vsce publish
7. $$: code --install-extension fileName.vsix

```
if not done say "ChatGpt or others AI
```
