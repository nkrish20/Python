# Python Repository

This repository contains simple Python programs.

## How to Create a New Branch

Creating a new branch in Git allows you to work on features, bug fixes, or experiments without affecting the main codebase. Here are several methods to create a new branch:

### Method 1: Create and Switch to a New Branch (Recommended)

```bash
git checkout -b <branch-name>
```

This command creates a new branch and switches to it immediately.

**Example:**
```bash
git checkout -b feature/add-calculator
```

### Method 2: Create a Branch Without Switching

```bash
git branch <branch-name>
```

This creates a new branch but keeps you on your current branch.

**Example:**
```bash
git branch bugfix/fix-typo
```

To switch to the newly created branch:
```bash
git checkout bugfix/fix-typo
```

### Method 3: Using Git Switch (Git 2.23+)

```bash
git switch -c <branch-name>
```

This is the modern way to create and switch to a new branch.

**Example:**
```bash
git switch -c feature/new-feature
```

### Method 4: Create a Branch from a Specific Commit

```bash
git checkout -b <branch-name> <commit-hash>
```

**Example:**
```bash
git checkout -b hotfix/urgent-fix abc1234
```

### Branch Naming Conventions

Using consistent branch naming conventions helps keep your repository organized:

- **Feature branches**: `feature/feature-name` or `feat/feature-name`
  - Example: `feature/user-authentication`
  
- **Bug fix branches**: `bugfix/bug-description` or `fix/bug-description`
  - Example: `bugfix/login-error`
  
- **Hotfix branches**: `hotfix/critical-fix`
  - Example: `hotfix/security-patch`
  
- **Experimental branches**: `experiment/experiment-name`
  - Example: `experiment/new-algorithm`

### Best Practices

1. **Create descriptive branch names**: Use clear, descriptive names that explain the purpose of the branch.

2. **Keep branches short-lived**: Merge branches back into the main branch regularly to avoid conflicts.

3. **Pull latest changes**: Before creating a new branch, pull the latest changes from the remote repository:
   ```bash
   git pull origin main
   git checkout -b <branch-name>
   ```

4. **Push your branch to remote**: After creating a local branch, push it to the remote repository:
   ```bash
   git push -u origin <branch-name>
   ```

5. **Delete branches after merging**: Clean up merged branches to keep your repository tidy:
   ```bash
   git branch -d <branch-name>  # Delete local branch
   git push origin --delete <branch-name>  # Delete remote branch
   ```

### Checking Your Current Branch

To see which branch you're currently on:
```bash
git branch
```

The current branch is marked with an asterisk (*).

To see all branches (local and remote):
```bash
git branch -a
```

### Common Workflow Example

```bash
# 1. Make sure you're on the main branch
git checkout main

# 2. Pull the latest changes
git pull origin main

# 3. Create and switch to a new branch
git checkout -b feature/my-new-feature

# 4. Make your changes and commit them
git add .
git commit -m "Add new feature"

# 5. Push the branch to remote
git push -u origin feature/my-new-feature

# 6. Create a pull request on GitHub
# (Done through the GitHub web interface)

# 7. After the pull request is merged, delete the branch
git checkout main
git pull origin main
git branch -d feature/my-new-feature
```

## Running the Programs

To run the hello world program:

```bash
python3 hello.py
```

## Contributing

When contributing to this repository:

1. Create a new branch for your changes
2. Make your changes and commit them with clear messages
3. Push your branch to the remote repository
4. Create a pull request for review

## License

This is a learning repository for Python programming.
