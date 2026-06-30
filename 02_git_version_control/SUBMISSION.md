<p align="center">
  <img src="../../vyoma.png" alt="Vyoma Systems" width="200"/>
</p>

# Module 02 — Git & Version Control · Submission

> Fill in the sections below. For each task, paste the exact commands you ran and add a
> screenshot to the `screenshots/` folder, then reference it as shown. Replace the placeholder
> text and image names with your own.

---

## Task 1 — Publish your first repository

### Commands I used

```bash
# Paste the commands you ran here
mkdir 
cd
git config --global user.name "Your Name"
git config --global user.email "Your email@exampleemali.com"
git config --global init.defaultBranch main
git config list
git init
echo
git status
git add <file name>
git add .
git commit -m "message"
git log
git log --oneline
git remote add origin <link>
git remote -v
git push -u origin main

```

### Link to my GitHub repository

<!-- Paste the URL of your repository on GitHub -->
`https://github.com/prakashsivetcollege/learn_git.git`

### Screenshot

<!-- Save your screenshot in the screenshots/ folder, e.g. screenshots/task1.png -->
![Task 1 — repository on GitHub](screenshots/task1.png)

---

## Task 2 — Branch, modify, and merge

### Commands I used

```bash
# Paste the commands you ran here
cd learn_git
git add .
git branch
git checkout main
git merge feature 
git log --oneline --graph --all
git git push -u origin main
```

### Screenshot

![Task 2 — git log graph](screenshots/task2.png)

---

## Optional stretch goal — fork & pull request

<!-- If you completed the stretch goal, paste your pull request link here. Otherwise, delete this section. -->
`https://github.com/prakashsivetcollege/learn_git`
