# Git for Dummies

**A practical beginner's guide to Git and GitHub on Windows**

*Build confidence with HTML, CSS, PHP and JavaScript projects.*

---

## Table of Contents

1. [What you will learn](#what-you-will-learn)
2. [The big idea: version control](#the-big-idea)
3. [Git vs GitHub](#git-vs-github)
4. [Five words to know](#five-words)
5. [Install Git on Windows](#install)
6. [Check the installation](#check-install)
7. [Configure your identity](#configure)
8. [Create a GitHub account](#github-account)
9. [Create a new GitHub repository](#create-repo)
10. [SSH: what and why?](#ssh-why)
11. [Create an SSH key](#ssh-key)
12. [Start the SSH agent](#ssh-agent)
13. [Add your public key to GitHub](#ssh-add-key)
14. [Test SSH connection](#ssh-test)
15. [Create a local web project](#local-project)
16. [Initialize your local repository](#git-init)
17. [Stage and commit your first files](#first-commit)
18. [Understand the everyday workflow](#daily-workflow)
19. [Connect your local repo to GitHub](#connect-remote)
20. [Quick command cheat sheet](#cheatsheet)
21. [Troubleshooting](#troubleshooting)

---

## 1. What you will learn

- Understand Git and GitHub
- Install and configure Git on Windows
- Create a GitHub repository
- Set up SSH authentication
- Track project changes with commits
- Push, pull, clone and branch
- Complete a small web-project workflow

---

## 2. The big idea: version control

Imagine editing a website and accidentally breaking it. Version control records meaningful checkpoints of your project so you can review changes and return to an earlier version.

> **Git is your project's history and safety net.**

---

## 3. Git vs GitHub

| Git | GitHub |
| --- | --- |
| A version-control tool running on your computer. It tracks file changes and stores project history. | A website that hosts Git repositories online. It helps you back up code, share work and collaborate. |

**Think:** Git = the tool; GitHub = an online home for Git projects.

---

## 4. Five words to know

  **Repository (repo)** A project folder tracked by Git. **Commit** A named checkpoint of your project. **Branch** An independent line of work. **Remote** Another copy of the repository, often on GitHub. **Push / Pull** Send your commits to / bring commits from the remote.

---

## 5. Install Git on Windows

1. Visit [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Download the **Git for Windows** installer.
3. Run the installer. Defaults are suitable for most beginners.
4. Keep **Git Bash** and **Git Credential Manager** selected if offered.
5. Finish installation.

**Open Git Bash** from the Start menu, or use Windows Terminal / PowerShell.

---

## 6. Check the installation

Open Git Bash or PowerShell and run:

```
git --version
```

You should see a version number, for example:

```
git version 2.x.x
```

If Windows says *"git is not recognized"*, close and reopen the terminal. If it still fails, rerun the installer and ensure **Git is added to PATH**.

---

## 7. Configure your identity

Run these commands **once** on your computer:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check your settings:

```
git config --global --list
```

> Use an email address you have verified on GitHub, or your GitHub `noreply` address if you want to keep your email private.

---

## 8. Create a GitHub account

1. Visit [https://github.com](https://github.com)
2. Choose **Sign up** and follow the account setup steps.
3. Verify your email address.
4. Sign in.

*A GitHub account is separate from the Git program installed on your computer.*

---

## 9. Create a new GitHub repository

1. On GitHub, click the **+** menu, then **New repository**.
2. **Repository name:** `my-first-website`
3. Add a short description (optional).
4. Choose **Public** for a portfolio project, or **Private** for restricted access.
5. For this exercise, **leave README, .gitignore and license unchecked**.
6. Click **Create repository**.

> We leave it empty because we will push an existing local project.

---

## 10. SSH: what and why?

SSH is a secure way for your computer to authenticate to GitHub. You create a **key pair**:

- **Private key:** stays on your computer. **Never share it.**
- **Public key:** added to your GitHub account.

Once configured, Git can connect without repeatedly asking you to sign in.

---

## 11. Create an SSH key (Windows)

Open PowerShell and run:

```
ssh-keygen -t ed25519 -C "you@example.com"
```

Press **Enter** to accept the suggested file location:

```
C:\Users\YOUR-NAME\.ssh\id_ed25519
```

> Choose a passphrase when prompted for added protection. Keep the private key file `id_ed25519` secret. The public key is `id_ed25519.pub`.

---

## 12. Start the SSH agent

**Open PowerShell as Administrator** and run:

```
Get-Service -Name ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
```

Close the admin window. In a **normal** PowerShell window, run:

```
ssh-add $env:USERPROFILE\.ssh\id_ed25519
```

> If your environment uses Git Bash's SSH instead, follow GitHub's Windows-specific SSH-agent guidance.

---

## 13. Add your public key to GitHub

In PowerShell, copy the public key:

```
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | Set-Clipboard
```

On GitHub:

1. Profile picture → **Settings**
2. **SSH and GPG keys** → **New SSH key**
3. Give it a title such as *"My Windows PC"*.
4. Paste the public key and click **Add SSH key**.

> **Only upload the `.pub` file contents — not the private key.**

---

## 14. Test SSH connection

In PowerShell or Git Bash, run:

```
ssh -T git@github.com
```

> The first connection may ask you to confirm GitHub's host fingerprint. Verify it against [GitHub's published SSH fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) before accepting.

A successful test greets your GitHub username. It may also say that GitHub does not provide shell access — that is normal.

Example successful output:

```
Hi YOUR-USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 15. Create a local web project

Open PowerShell and create a practice folder:

```
mkdir $HOME\Projects
cd $HOME\Projects
mkdir my-first-website
cd my-first-website
```

Create these files in the folder using VS Code or another editor:

- `index.html`
- `style.css`
- `script.js`
- `README.md`

> Add a PHP file later if your project needs it, for example `contact.php`.

---

## 16. Initialize your local repository

From inside the project folder, run:

```
git init -b main
```

This starts tracking the folder with Git and creates the `main` branch.

Check the repository:

```
git status
```

> Git stores its internal history in a hidden folder named `.git`. **Do not manually edit or delete it.**

---

## 17. Stage and commit your first files

Tell Git which files to include:

```
git add .
```

Create a checkpoint:

```
git commit -m "Initial website structure"
```

Remember the three-step idea:

```
EDIT files  →  STAGE selected changes  →  COMMIT a checkpoint
```

---

## 18. Understand the everyday workflow

1. Edit your HTML, CSS, PHP or JavaScript files.
2. See what changed: `git status`
3. Review the differences: `git diff`
4. Stage the changes: `git add index.html`
5. Save a checkpoint: `git commit -m "Add homepage content"`
6. Send it to GitHub: `git push`

> **Small, meaningful commits are easier to understand.**

---

## 19. Connect your local repo to GitHub

Copy the **SSH** repository address from your GitHub repository page. It looks like:

```
git@github.com:YOUR-USERNAME/my-first-website.git
```

Add it as the remote named `origin`:

```
git remote add origin git@github.com:YOUR-USERNAME/my-first-website.git
```

Check it:

```
git remote -v
```

Now push for the first time:

```
git push -u origin main
```

> The `-u` flag links your local `main` branch to `origin/main`, so future pushes only need `git push`.

---

## 20. Quick command cheat sheet

| Task | Command |
| --- | --- |
| Check Git version | `git --version` |
| Set your name | `git config --global user.name "Your Name"` |
| Set your email | `git config --global user.email "you@example.com"` |
| List all settings | `git config --global --list` |
| Create SSH key | `ssh-keygen -t ed25519 -C "you@example.com"` |
| Test SSH to GitHub | `ssh -T git@github.com` |
| Start a new repo | `git init -b main` |
| See what changed | `git status` |
| See line-by-line differences | `git diff` |
| Stage a single file | `git add index.html` |
| Stage everything | `git add .` |
| Commit a checkpoint | `git commit -m "Message here"` |
| Add a remote called origin | `git remote add origin git@github.com:USER/REPO.git` |
| Verify the remote | `git remote -v` |
| Change the remote URL | `git remote set-url origin git@github.com:USER/REPO.git` |
| First push (link branch) | `git push -u origin main` |
| Later pushes | `git push` |
| Pull latest from remote | `git pull` |
| Clone an existing repo | `git clone git@github.com:USER/REPO.git` |
| List branches | `git branch` |
| Create and switch to a new branch | `git checkout -b feature/css` |
| Switch to an existing branch | `git checkout main` |
| View commit history | `git log --oneline` |
| See all remotes and branches | `git branch -a` |

---

## 21. Troubleshooting

| Problem | Fix |
| --- | --- |
| `git is not recognized` | Close and reopen the terminal. If it persists, rerun the installer and ensure Git is on PATH. |
| `remote: No anonymous write access` | You are pushing via HTTPS without credentials. Switch to SSH (Section 20) or use a Personal Access Token. |
| `Authentication failed` | Wrong password. GitHub no longer accepts account passwords over HTTPS — use a PAT or SSH. |
| `Permission denied (publickey)` | Your public key is not on GitHub, or the SSH agent isn't running. Recheck Sections 12–14. |
| `fatal: remote origin already exists` | Use `git remote set-url origin <new-url>` instead of `git remote add`. |
| `fatal: not a git repository` | You're outside the project folder. Run `cd` into it, or run `git init -b main` first. |
| `error: failed to push some refs` | Remote has commits you don't have. Run `git pull --rebase` first, then push. |
| Push takes forever | You may have accidentally added a huge file (video, node_modules, .zip). Add it to `.gitignore` and remove it from staging. |
| Committed a password or token | Revoke the credential immediately on the provider's site. Then rewrite history with `git filter-repo` if needed — but revocation is mandatory. |

---

## Recommended .gitignore for a web project

```
# OS junk
.DS_Store
Thumbs.db

# Editor junk
.vscode/
.idea/
*.swp

# Node (if you add tooling later)
node_modules/

# Environment secrets
.env
.env.local

# Build output
dist/
build/
```

---

## Branch workflow used in this course

Each unit adds one layer without disturbing the previous one. Branches keep the diffs small and reviewable.

| Branch | Adds |
| --- | --- |
| `main` | Static HTML prototype |
| `feature/css` | `assets/css/style.css` + `<link>` tags |
| `feature/javascript` | `assets/js/app.js` + `<script>` tags |
| `feature/php-mysql` | Server-side CRUD |

```
# Example: create and push the CSS branch
git checkout main
git pull
git checkout -b feature/css

# ... edit files ...

git add .
git commit -m "Unit 3: add stylesheet and link tags"
git push -u origin feature/css
```

---

## Golden rules

1. **Commit small and often.** One idea per commit.
2. **Commit messages are for humans.** "Fix broken iframe on teachers page" beats "update".
3. **Never commit secrets.** Tokens, passwords, and keys stay out of the repo.
4. **Pull before you push** if others are working on the same branch.
5. **Branch for every unit.** Keeps the teacher's review easy and your history clean.
6. **Read the error.** Git's messages tell you exactly what went wrong.

---

*CSC329 Web Technology · Tribhuvan University · B.Sc. CSIT 5th Semester*
