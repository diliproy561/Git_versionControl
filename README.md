<img width="1919" height="861" alt="Screenshot 2025-12-26 153454" src="https://github.com/user-attachments/assets/ae212363-02e4-408e-b55e-290a971de110" />


# Git Version Control & GitHub Practice

## 📌 Project Overview

This repository is created to learn and practice **Git Version Control and GitHub**. The main objective is to understand how Git works in real-world project management, track code changes, manage different versions, collaborate with developers, and deploy projects using GitHub.

Throughout this project, I practice essential Git commands and workflows to build a strong foundation in version control and source code management.

## 🎯 Learning Objectives

- Understand Git and version control concepts.
- Initialize and manage Git repositories.
- Track changes and maintain project history.
- Work with branches and merge changes.
- Understand Git commits and staging.
- Manage remote repositories using GitHub.
- Push local projects to GitHub.
- Pull and fetch changes from remote repositories.
- Resolve merge conflicts.
- Understand how Git supports team collaboration.
- Learn the basics of project deployment using GitHub.

## 🛠️ Technologies & Tools

| Tool | Purpose |
|---|---|
| Git | Version control system |
| GitHub | Remote repository hosting |
| VS Code | Code editor |
| Git Bash / Terminal | Execute Git commands |
| Markdown | Documentation |

## 📚 Git Commands Practiced

### 1. Git Configuration
```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
git config --list
```

### 2. Repository Initialization
```bash
git init
git status
```

### 3. Tracking Changes
```bash
git add .
git add filename
git status
```

### 4. Committing Changes
```bash
git commit -m "Initial commit"
git log
git log --oneline
```

### 5. Branch Management
```bash
git branch
git branch branch-name
git checkout branch-name
git switch branch-name
git switch -c new-branch
git merge branch-name
```

### 6. GitHub Remote Repository
```bash
git remote add origin <repository-url>
git remote -v
git push -u origin main
git pull origin main
git fetch origin
```

### 7. Undo and Reset Changes
```bash
git restore filename
git reset filename
git reset --soft HEAD~1
git revert <commit-id>
```

### 8. Clone a Repository
```bash
git clone <repository-url>
```

## 🔄 Basic Git Workflow

The general Git workflow practiced in this repository:

1. **Initialize:** Create a local Git repository.
2. **Modify:** Create or update project files.
3. **Stage:** Add changes to the staging area.
4. **Commit:** Save changes with meaningful commit messages.
5. **Push:** Upload local commits to GitHub.
6. **Pull:** Retrieve the latest changes from GitHub.
7. **Branch & Merge:** Manage different development tasks using branches.

```text
Working Directory
       |
       v
   git add .
       |
       v
  Staging Area
       |
       v
 git commit -m
       |
       v
 Local Repository
       |
       v
  git push
       |
       v
 GitHub Repository
```

## 📂 Repository Structure

```text
Git-Version-Control/
│
├── README.md
├── basic-commands/
├── branch-management/
├── merge-conflicts/
├── remote-repository/
├── git-workflow/
└── project-deployment/
```

*Note: The directory structure may evolve as I continue practicing and adding new topics.*

## 🚀 Project Goals

By completing this practice project, I aim to:

- Become comfortable with Git commands in real-world scenarios.
- Understand how developers manage source code.
- Learn version control practices used in DevOps workflows.
- Understand how GitHub integrates with CI/CD pipelines.
- Build a foundation for automated project deployment.

## 📈 Learning Progress

- [x] Git installation and configuration
- [x] Repository initialization
- [x] Basic Git commands
- [x] Tracking and committing changes
- [x] Connecting local repositories to GitHub
- [ ] Advanced branch management
- [ ] Merge conflict resolution
- [ ] Git collaboration workflow
- [ ] GitHub Actions and CI/CD integration
- [ ] Automated project deployment

## 👨‍💻 Author

**Dilip Kumar Roy**

Associate Service Desk Engineer | Aspiring DevOps Engineer

This repository is part of my hands-on learning journey to strengthen my understanding of Git, GitHub, version control, and DevOps practices.

---

⭐ If you find this repository useful, feel free to explore it!
