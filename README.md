# Fix: Workspace Trust Error in Claude Code

## Problem

When running `claude remote-control` on Windows, the following error occurs:

```
Error: Workspace not trusted. Please run `claude` in C:\Program Files\Git first to review and accept the workspace trust dialog.
```

This happens because Claude Code requires explicit workspace trust before executing commands in a directory. The workspace trust dialog must be accepted interactively before `remote-control` mode can be used.

## Solution

### Step 1: Open a terminal and navigate to your project directory

```bash
cd "C:\Program Files\Git"
```

Or navigate to whichever directory you want to use as your workspace.

### Step 2: Run `claude` interactively first

```bash
claude
```

This will display the workspace trust dialog. Review the workspace path and accept it.

### Step 3: Run `claude remote-control` again

After trusting the workspace, `remote-control` mode will work:

```bash
claude remote-control
```

## Alternative: Trust via settings

You can also pre-trust directories by adding them to your Claude Code settings. In `~/.claude/settings.json`, add:

```json
{
  "trustedDirectories": [
    "C:\\Program Files\\Git",
    "C:\\Users\\<your-username>\\projects"
  ]
}
```

## Notes

- Workspace trust is a security feature that prevents Claude from executing commands in untrusted directories.
- Each new workspace directory needs to be trusted before first use.
- On Windows, paths with spaces (like `C:\Program Files\Git`) must be quoted in the terminal.
