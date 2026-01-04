# Setup Guide: Connecting Your Local Directory to GitHub

This guide will help you connect your local file directory to the `cmcecora/glow-effect` remote repository on GitHub.

## Prerequisites

- Git installed on your machine ([Download Git](https://git-scm.com/downloads))
- A GitHub account
- Access permissions to the `cmcecora/glow-effect` repository

## Option 1: Clone the Repository (Recommended)

If you're starting fresh, the easiest way is to clone the repository:

```bash
# Clone the repository to your local machine
git clone https://github.com/cmcecora/glow-effect.git

# Navigate into the cloned directory
cd glow-effect
```

## Option 2: Connect an Existing Local Directory

If you already have files in a local directory that you want to push to this repository:

### Step 1: Initialize Git (if not already initialized)

```bash
# Navigate to your local directory
cd /path/to/your/local/directory

# Initialize git if not already done
git init
```

### Step 2: Add the Remote Repository

```bash
# Add the GitHub repository as a remote named 'origin'
git remote add origin https://github.com/cmcecora/glow-effect.git

# Verify the remote was added correctly
git remote -v
```

### Step 3: Configure Your Git Identity

```bash
# Set your name (replace with your actual name)
git config user.name "Your Name"

# Set your email (replace with your GitHub email)
git config user.email "your.email@example.com"
```

### Step 4: Pull Existing Changes (if any)

```bash
# Fetch the latest changes from the remote repository
git fetch origin

# If the remote has a main branch with content, merge it
git pull origin main --allow-unrelated-histories
# Or if the default branch is 'master':
# git pull origin master --allow-unrelated-histories
```

### Step 5: Stage Your Files

```bash
# Add all files in your directory to staging
git add .

# Or add specific files
git add filename1.txt filename2.js
```

### Step 6: Commit Your Changes

```bash
# Commit your staged changes with a descriptive message
git commit -m "Initial commit: Add local files to repository"
```

### Step 7: Push to GitHub

```bash
# Push your changes to the main branch
git push -u origin main

# Or if using master branch:
# git push -u origin master

# For subsequent pushes, you can simply use:
# git push
```

## Common Workflows

### Making Changes and Pushing

```bash
# 1. Make changes to your files

# 2. Check what files have changed
git status

# 3. Stage the changes
git add .

# 4. Commit the changes
git commit -m "Description of your changes"

# 5. Push to GitHub
git push
```

### Pulling Latest Changes

```bash
# Fetch and merge the latest changes from GitHub
git pull
```

### Creating a New Branch

```bash
# Create and switch to a new branch
git checkout -b feature-branch-name

# Push the new branch to GitHub
git push -u origin feature-branch-name
```

## Troubleshooting

### Authentication Issues

If you encounter authentication issues when pushing:

1. **Using HTTPS**: You may need to use a Personal Access Token (PAT) instead of your password
   - Go to GitHub Settings → Developer settings → Personal access tokens
   - Generate a new token with `repo` permissions
   - Use the token as your password when prompted

2. **Using SSH**: Set up SSH keys for easier authentication
   ```bash
   # Generate SSH key
   ssh-keygen -t ed25519 -C "your.email@example.com"
   
   # Add SSH key to ssh-agent
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   
   # Add the SSH key to your GitHub account (copy the output)
   cat ~/.ssh/id_ed25519.pub
   
   # Change remote to use SSH
   git remote set-url origin git@github.com:cmcecora/glow-effect.git
   ```

### Merge Conflicts

If you encounter merge conflicts when pulling:

```bash
# 1. Pull the latest changes (you'll see conflict messages)
git pull

# 2. Open the conflicted files and resolve the conflicts
# (Look for <<<<<<, ======, and >>>>>> markers)

# 3. Stage the resolved files
git add .

# 4. Commit the merge
git commit -m "Resolve merge conflicts"

# 5. Push the changes
git push
```

### Viewing History

```bash
# View commit history
git log

# View a simplified one-line history
git log --oneline

# View changes in a specific commit
git show <commit-hash>
```

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [GitHub Hello World Tutorial](https://guides.github.com/activities/hello-world/)

## Need Help?

If you encounter any issues, please open an issue in the repository or contact the repository maintainers.
