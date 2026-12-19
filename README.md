<img src="images/icon.png" width="96" alt="Command Utility icon">

# Command Utility

**Save any code as a snippet in one keystroke. Type `/name` to put it back.**

Stop digging through old projects for code you've already written. Command Utility is a snippet manager for VS Code, with no JSON files and no snippet syntax to learn.

### [Install it free from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=ryanddware.command-utility)

Or from the command line:

```sh
code --install-extension ryanddware.command-utility
```

## How it works

Select some code, press `Ctrl+Cmd+S` (`Ctrl+Alt+S` on Windows and Linux), give it a name, and from then on typing `/name` anywhere inserts it.

![Select code, press Ctrl+Cmd+S, name it, then type /name to insert it](images/demo.gif)

## What you get

- **Save in one keystroke.** Select code, press the shortcut, type a name.
- **Type `/name` to insert.** It expands as soon as you finish the name. Type `/` on its own to see your whole list, most used first.
- **A sidebar for everything.** Click a snippet to insert it, right-click to organize it, drag it to move it.
- **Cursor spots.** Put `{cursor}` in a snippet to pick where you land. Add `{cursor1}` and `{cursor2}` to Tab through several.
- **Bring your VS Code snippets.** Import them with one command, and export yours any time, so you're never locked in.
- **The same snippets on every machine,** through VS Code's own Settings Sync.
- **Share with your team.** Put snippets in your repo, and teammates with the extension get them free.

<img src="images/sidebar.png" alt="The Command Utility sidebar: snippets grouped into git, js, python, react and sql folders" width="460">

<img src="images/cursor-spot.gif" alt="Typing /pymain in a Python file inserts if __name__ == &quot;__main__&quot;: with main() selected, ready to type over" width="600">

The [Marketplace page](https://marketplace.visualstudio.com/items?itemName=ryanddware.command-utility) has the full guide to features, shortcuts and team snippets.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Personal snippets | 15 | Unlimited |
| `/name` insert, folders, tags | ✅ | ✅ |
| Sync across machines | ✅ | ✅ |
| Use team snippets from a repo | ✅ | ✅ |
| Share snippets with your team | 3 | Unlimited |
| Snippets per language | | ✅ |

**[Get Pro](https://ryandware.gumroad.com/l/qpyiqp)** is a one-time purchase, not a subscription, and one key works on all your machines. For help with a purchase or license key, reply to your Gumroad receipt email.

## Report a bug or suggest a feature

This repository is the place for feedback. [Open an issue](../../issues/new/choose) and pick **Bug report** or **Feature request**.

For bugs, it helps a lot to include your VS Code version (**Help → About**), your operating system, and the steps that cause the problem.

Questions, tips, or just want to chat? [Join the community Discord](https://discord.gg/V75awbtTxs).

## Privacy

Your snippets stay on your machine, in VS Code's own storage. They leave it only through VS Code Settings Sync, if you turn that on, or through a team file you commit yourself. The extension contacts the internet only to check a Pro license key with Gumroad.

## About this repository

This repository holds documentation, images and issue tracking. The extension's source code is not public.
