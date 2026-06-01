# Obsidian GitHub Sync Template

An Obsidian vault template configured to automatically backup to GitHub.

---

## 📋 Prerequisites

1. **Obsidian** - https://obsidian.md
2. **GitHub Account** - https://github.com
3. **Git** - Download from https://git-scm.com/downloads

---

## 🚀 Getting Started

### Step 1: Download this template

1. Click the green **"Code"** button → **"Download ZIP"**
2. Unzip where you want your vault to live

### Step 2: Create a GitHub repository

1. Go to https://github.com → **"+"** (top right) → **"New repository"**
2. Name: `my-obsidian-vault` (or your preferred name)
3. Click **"Create repository"**
4. **IMPORTANT**: Copy the repository URL (e.g., `https://github.com/your-username/my-obsidian-vault.git`)

### Step 3: Open folder in Obsidian

1. Open **Obsidian**
2. Click **"Open folder as vault"**
3. Navigate to the template folder and select it
4. Click **"Open"**

### Step 4: Install Obsidian Git plugin

1. In Obsidian, go to **Settings** (⚙️) → **Community plugins**
2. Search for **"Obsidian Git"** and install it
3. After installing, click **"Enable"**

### Step 5: Configure the plugin

1. Go to **Settings** → **Obsidian Git**
2. Configure these values:

| Option | Recommended Value |
|--------|-------------------|
| **Commit message** | `${date}: ${msg}` |
| **Auto commit interval** | `30` (minutes) |
| **Auto pull interval** | `30` (minutes) |
| **Disable push on backup** | ☐ (leave unchecked) |
| **Disable pull on backup** | ☐ (leave unchecked) |

3. **BEFORE closing Settings**, go to **Community plugins → Obsidian Git** and click **"Set remote repo"**
4. Paste the GitHub URL from Step 2 (e.g., `https://github.com/your-username/my-obsidian-vault.git`)
5. If it asks for authentication, see the **"Configure GitHub"** section below

### Step 6: Push your vault for the first time

1. Press `Ctrl+P` (or `Cmd+P` on Mac)
2. Type `Obsidian Git: Commit` and select it
3. Then type `Obsidian Git: Push` and select it
4. Done! Your vault is now on GitHub

---

## ✅ Daily Use (Automatic)

Once configured, the plugin handles everything:

- Every **30 minutes** it will save your changes to GitHub (auto commit)
- Every **30 minutes** it will pull changes from GitHub (auto pull)

### Manual save

If you want to save immediately:

1. Press `Ctrl+P` → `Obsidian Git: Push`

---

## 🔧 GitHub Authentication Setup

### Option 1: Personal Access Token (Recommended)

1. On GitHub.com → Your photo → **Settings**
2. Left sidebar → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
3. Click **"Generate new token"**
4. Name: `obsidian-backup`
5. Scopes: ☑️ `repo` (Full repository access)
6. Click **"Generate token"**
7. **Copy the token** (save it, you won't see it again)

Then in Obsidian Git, when it asks for authentication:
- Username: your GitHub username
- Password: the token you just copied

### Option 2: GitHub CLI

1. Install GitHub CLI from https://cli.github.com
2. Open terminal and run: `gh auth login`
3. Follow the prompts

---

## 📥 Accessing Your Vault on Another Computer

1. Go to your repository on GitHub.com
2. Click **"Code"** → **"Download ZIP"**
3. Unzip and open the folder in Obsidian
4. Install **Obsidian Git** plugin and configure with the same repo URL

---

## 📁 Template Structure

```
📂 Your-Vault/
├── 📂 Plantilla/
│   ├── 📄 Daily template.md
│   ├── 📄 Weekly template.md
│   └── 📄 Monthly template.md
├── 📂 Notas/
│   └── 📄 Welcome.md
├── 📂 Plantillas Obsidian/
│   ├── 📄 Quick note.md
│   └── 📄 Task.md
├── 📄 README.md
└── 📄 .gitignore
```

---

## ⚠️ Important Notes

- **Don't delete `.gitignore`** - Prevents uploading unnecessary files
- **GitHub limit**: 100MB per file, 5GB per repository
- **Manual commit before closing** if you made important changes

---

## 🆘 Troubleshooting

### "Authentication failed"
- Solution: Configure the token correctly or use GitHub CLI (`gh auth login`)

### "Nothing to commit"
- The plugin already saved everything. Check GitHub that files are uploaded.

### "Plugin not working"
- Make sure it's **Enabled** in Community plugins
- Verify the remote repo URL is correct

### "How to know if plugin is working?"
- Check the plugin icon at the bottom of the left sidebar
- The timestamp shows when it last synchronized

---

## 📝 Useful Shortcuts

| Action | Shortcut |
|--------|---------|
| Manual commit | `Ctrl+P` → `Obsidian Git: Commit` |
| Manual push | `Ctrl+P` → `Obsidian Git: Push` |
| Manual pull | `Ctrl+P` → `Obsidian Git: Pull` |
| View status | `Ctrl+P` → `Obsidian Git: View remote log` |

---

Done! 🎉
