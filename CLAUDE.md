## Git Setup

This project includes a `.gitignore` but may not be initialized as a Git repository yet. Use this section when `git` commands fail in PowerShell on Windows.

### Git is not recognized

If you see:

```
git : The term 'git' is not recognized as the name of a cmdlet, function, script file, or operable program.
```

Git is not installed or not on your `PATH`. Install it with:

```powershell
winget install --id Git.Git -e --source winget
```

Or download the installer from https://git-scm.com/download/win.

During setup, keep **"Git from the command line and also from 3rd-party software"** enabled so `git` is added to `PATH`.

After installing, close and reopen your terminal (or restart Cursor), then verify:

```powershell
git --version
```

### Not a git repository

If you see:

```
fatal: not a git repository (or any of the parent directories): .git
```

Git is installed, but this folder has not been initialized. Choose one path below.

#### Fresh local repository

Use this when starting version control in this project folder:

```powershell
cd C:\Users\pc\Desktop\awwal-aliu-portfolio
git init
git status
```

When ready for the first commit:

```powershell
git add .
git commit -m "Initial commit"
```

Only create commits when explicitly requested.

#### Connect to an existing GitHub repository

Do not run `git init` if you should be cloning instead:

```powershell
git clone <your-repo-url>
```

To keep this folder and link it to a remote:

```powershell
git init
git remote add origin <your-repo-url>
git fetch
git branch -M main
git pull origin main
```

## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
