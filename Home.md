# 👋 Welcome 

Welcome to the WDCCxSESA-hackathon-25 wiki!

This is where you can find links and quick tips!

---

# 📝 WDCC x SESA Hackathon Details

[Information Canva Link](https://www.canva.com/design/DAGs8P_EgZ8/RFRD3hn5aqmwpy3zdmXWZw/view?utm_content=DAGs8P_EgZ8&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h30a46382ed#9)

---

# 🎨 Design

Here's the link to the [WDCCxSESA Hackathon Figma Design](https://www.figma.com/design/8SIyuUGWTrjYwenaOzvgXe/WDCCxSESA-Hackathon?node-id=0-1&t=8uXbqITUoxp0f9vL-1)

---

# 📦 Custom Shapes Generator

Here's the link to the [Fancy Border Radius Generator](https://9elements.github.io/fancy-border-radius/#30.29.24.30--.)

---

# 🔗 Help Links

Here are some helpful links for documentation and others.

- [React Docs](https://react.dev/learn) – Official learning and reference documentation for React.  
- [Next.js Docs](https://nextjs.org/docs) – Comprehensive guide to using Next.js features and APIs.  
- [Tailwind CSS Docs](https://tailwindcss.com/docs) – Utility-first CSS framework documentation.  
- [React Icons Docs](https://react-icons.github.io/react-icons/) – Popular icons as React components.

---

# 💽 Git

## 🔁 Basic Git Workflow

Here’s a simple step-by-step guide you can follow each time you're working on your branch:

1. `git status` – Check what’s changed.
2. `git pull` – Make sure you’re up to date with the remote repo.
3. `git status` – Check again to confirm the current state.
4. `git add <file>` or `git add .` – Stage the changes you want to commit.
5. `git commit -m "your message"` – Save your changes with a meaningful message.
6. `git push` – Upload your commit to GitHub.
7. Create a pull request in github (if needed) and link it to your GitHub ticket.

**Optional Extras:**
- `git checkout -b <branch-name>` – Create a new feature branch.
- `git merge <branch>` – Combine changes from another branch.
- `git pull origin <branch>` – Pull changes from a specific branch.

## 🔧 Common Git Commands

### 🛠️ Setup

- `git config --global user.name "Your Name"` – Set your Git username.  
- `git config --global user.email "your@email.com"` – Set your Git email.

### 📁 Repository Basics

- `git init` – Initialize a new Git repository.  
- `git clone <url>` – Clone a remote repo locally.

### 📄 Working with Changes

- `git status` – Show modified/staged files.  
- `git add <file>` – Stage a file for commit.  
- `git add .` – Stage all changes.  
- `git commit -m "message"` – Commit staged changes with a message.

### 📤 Pushing & Pulling

- `git push` – Push commits to remote repo.  
- `git pull` – Fetch and merge from remote.  
- `git fetch` – Get changes from remote (but don’t merge).

### 🌿 Branching

- `git branch` – List branches.  
- `git branch <name>` – Create a new branch.  
- `git checkout <name>` – Switch to another branch.  
- `git checkout -b <name>` – Create and switch to a new branch.  
- `git merge <branch>` – Merge a branch into your current one.

### 🔄 Stashing

- `git stash` – Temporarily save changes.  
- `git stash pop` – Reapply stashed changes.

### 🧹 Undoing Changes

- `git restore <file>` – Discard changes in file (safe).  
- `git reset --hard` – Discard all changes (dangerous).  
- `git reset <commit>` – Reset to a specific commit.  
- `git revert <commit>` – Undo a commit with a new one.

### 📜 Log & History

- `git log` – Show commit history.  
- `git log --oneline` – Condensed commit history.



---

# 🎫 GitHub Tickets (Issues) – What & How

## ✅ What are GitHub Tickets?

GitHub tickets (also called **Issues**) are used to track tasks, bugs, feature requests, or ideas related to a project. They help keep development organised and transparent.

## 🛠️ How to Use GitHub Tickets

- **Create a Ticket**  
  Go to the `Projects` tab in a GitHub repo.  
  Select our `WDCCxSESA Hackathon 25` project.  
  Click **"New Issue"** to create a new issue.  
  Give it a **title** and **description** (include steps, screenshots, or code if helpful).

- **Assign People**  
  Assign team members to work on the ticket.

- **Create Branch**  
  Click on your ticket and create a **new branch** using the sidebar on the right.  
  Copy and paste the two given git commands into your working terminal.

- **Track Progress**  
  Use **comments** to update, ask questions, or add context.  
  Reference commits or pull requests by writing things like: `add component` or `Fixes #3`.

- **Close the Ticket**  
  Once completed, close it manually or automatically by merging a pull request that includes `Fixes #ticket-number`.  
  Remember to delete the branch once merged! (You can always restore branches if need be)

## 🧠 Tips

- Break down big features into smaller tickets.  
- Use checklists `- [ ]` to track sub-tasks.  
- Prioritise using labels or project boards.

---

# 🧰 Installation – What to Install in Terminal

To get your development environment ready, here are some common terminal commands you'll likely need. These make sure everyone has the same setup to run the project smoothly.

## 🔧 Required Tools

### 1. **Node.js** and **npm**

Make sure Node.js (which includes npm) is installed:

```bash
node -v
npm -v
```

If not installed, download it from [nodejs.org](https://nodejs.org/) or use a version manager like `nvm`.

### 2. **pnpm** (Instead of npm/yarn)

We’re using `pnpm` as our package manager for faster and more efficient installs.

Install it globally:

```bash
npm install -g pnpm
```

Check it’s installed:

```bash
pnpm -v
```

## ⚙️ Project Setup

After you’ve cloned the repo, install dependencies:

```bash
pnpm install
```

## 🚀 Running the Dev Server

Start the development server with:

```bash
pnpm dev
```

## 🧪 (Optional) Useful Dev Tools

Here are some extra tools that might help:

- **ESLint**: Code linter for consistent code.
- **Prettier**: Code formatter.
- **VS Code Extensions**:  
  - Tailwind CSS IntelliSense  
  - ESLint  
  - Prettier  

If needed, install ESLint and Prettier with:

```bash
pnpm add -D eslint prettier
```