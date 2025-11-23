# GitHub-Manual
# What I've Learned About Git & GitHub

This project was created to help me learn how to use Git and GitHub while working in Visual Studio Code. Below is a summary of the key concepts I’ve learned and how I applied them.

---

## 🚀 What is Git?

Git is a **version control system** that tracks changes to code over time. It allows me to:

- Save snapshots of progress (commits)
- Revert to previous versions
- Work on new features without breaking the main code
- Collaborate with others in a structured way

Git runs locally on my machine, even without internet.

---

## 🌍 What is GitHub?

GitHub is a **cloud platform that hosts Git repositories** online. This lets me:

- Back up my code remotely
- Share my work publicly or privately
- Collaborate with others using branches, pull requests, and issues
- Deploy projects (e.g., GitHub Pages)

---

## 📦 Key Terms I Learned

| Term | Meaning |
|------|--------|
| **Repository (repo)** | Where project files and history are stored |
| **Commit** | A snapshot of changes with a message explaining what changed |
| **Branch** | A separate line of development |
| **Merge** | Combining branch changes into another branch |
| **Clone** | Copying an online repo to my computer |
| **Push** | Uploading commits to GitHub |
| **Pull** | Downloading new changes from GitHub |

---

## 💻 Using Git in Visual Studio Code

I learned how to:

1. **Initialize a repository**
   ```bash
   git init

2. **Stage and commit changes**
    ```bash 
    git add .
    git commit -m "Initial commit"

3. **Connect to a GitHub repo**
    ```bash
    git remote add origin <repo-url>

4. **Push to GitHub**
    ```bash
    git push -u origin main

## 🌱 Working with Branches
When working on projects, I learnt how to create my own branch and work on new features safely without affecting the main branch. The command is:
    ```bash
    git checkout -b feature/header

## Conclusion

Git and GitHub allow me to build projects in a structured, professional way and collaborate smoothly with others. They are essential tools in software development. Next steps could include learning how to resolve merge conflicts in more details, use GitHub Issues + Projects for task management, and try GitHub Actions for automation.

