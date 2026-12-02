# Git command checklist — FSD I Experiment 2

Replace `<repository-url>` with your own GitHub HTTPS URL.

## Method 1 — fsd1-exp2-init-method (start with git init)

```bash
git init
git remote add origin <repository-url>
git remote -v
git branch -M main
git add index.html
git commit -m "Initial commit"
git push -u origin main

git checkout -b feature-update
# Add <h1>Welcome!</h1> inside the body of index.html, then save.
git add index.html
git commit -m "Add welcome heading"
git push -u origin feature-update
```

Next, open a Pull Request on GitHub from `feature-update` into `main`, merge it, then run:

```bash
git checkout main
git pull
git log --oneline --graph --all
```

## Method 2 — fsd1-exp2-clone-method (start with git clone)

Create the GitHub repository with a README, then:

```bash
git clone <repository-url>
cd fsd1-exp2-clone-method
```

Create `index.html` with the initial heading and paragraph shown in the assignment, then:

```bash
git add index.html
git commit -m "Add homepage with heading and paragraph"
git push

git checkout -b feature-update
```

Change the paragraph on `feature-update` to:

```html
<p>This is our very first feature</p>
```

Then commit it:

```bash
git add index.html
git commit -m "Reword feature paragraph on feature-update"
git checkout main
```

On `main`, change that same paragraph to:

```html
<p>This is our main homepage</p>
```

Then:

```bash
git add index.html
git commit -m "Reword paragraph directly on main"
git merge feature-update
```

Resolve the conflict by keeping both paragraph lines, remove all conflict markers, save, then:

```bash
git add index.html
git commit -m "Merge feature-update into main, resolving conflict"
git push
git log --oneline --graph --all
```

**Important:** The files in this ZIP are the project content. Uploading them through GitHub's web interface alone will not create the branch, Pull Request, merge-conflict, and commit-history evidence required by the practical procedure. Run the commands above to produce that history.
