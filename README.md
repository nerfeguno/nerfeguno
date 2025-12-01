# Git Basics with Real-Life Examples

## 1. Paano mag-login sa Git sa Terminal

Kapag gusto mo mag-push sa GitHub gamit ang terminal, kailangan mo muna i-set yung account mo.

### Step 1: Set username

```bash
git config --global user.name "YourName"
```

### Step 2: Set email

```bash
git config --global user.email "youremail@example.com"
```

### Step 3: Login using PAT (Personal Access Token)

Sa GitHub, gumawa ka ng **Personal Access Token** (parang password pang-terminal).

Pag nag-push ka, hihingi ito ng:

```
Username: your_github_username
Password: your_personal_access_token
```

---

## 2. Simplest Real-Life Example

### Scenario: Gumagawa ka ng "School Project Website" sa folder na `my-website`.

### Step 1: Gumawa ng folder

```bash
mkdir my-website
cd my-website
```

### Step 2: Initialize Git

```bash
git init
```

### Step 3: Gumawa ng file (halimbawa `index.html`)

```html
<h1>Hello World</h1>
```

### Step 4: I-add changes

```bash
git add .
```

### Step 5: I-commit

```bash
git commit -m "Initial project setup"
```

### Step 6: I-connect sa GitHub Repo

```bash
git remote add origin https://github.com/yourname/my-website.git
```

### Step 7: First push

```bash
git push -u origin main
```

(dito usually mag-aask ng username + token)

---

## 3. Scenario: Nagdagdag Ka ng Bagong Feature

Halimbawa nag-add ka ng "About Page".

```bash
git add .
git commit -m "Add about page"
git push
```

Ayun, updated na ulit sa GitHub.

---

## 4. Scenario: Gumawa ng Branch para Safe yung Changes

Gusto mo gumawa ng "Dark Mode" but ayaw mo ma-break yung main.

### Create branch

```bash
git checkout -b dark-mode
```

### After editing files

```bash
git add .
git commit -m "Add dark mode toggle"
```

### Merge to main kapag ok na

```bash
git checkout main
git merge dark-mode
```

### Then push

```bash
git push
```

---

## 5. Scenario: Nagkamali ng File na Na-add

Halimbawa na-add mo yung `node_modules` (oops!)

### Remove from staging

```bash
git reset node_modules/
```

### Add to .gitignore

```
node_modules/
```

---

## 6. Scenario: Undo Last Commit

Kung nakalimutan mo mag-include ng file pero gusto mo i-keep changes:

```bash
git reset --soft HEAD~1
```

Kung gusto mo burahin talaga:

```bash
git reset --hard HEAD~1
```

---

## 7. Scenario: Pull Latest Changes

Lalo na kapag team project:

```bash
git pull
```

---

## ## 8. Team Project Scenarios

Kapag group project sa school or trabaho, eto yung pinaka-common na nangyayari.

---

### **Scenario A: Kailangan mo kunin updates ng kasama mo**

Bago ka mag-edit, laging:

```bash
git pull
```

Para iwas conflict at outdated code.

---

### **Scenario B: May nag-edit ng parehong file (Merge Conflict)**

Example conflict markings:

```
<<<<<<< HEAD
Code mo
=======
Code ng teammate mo
>>>>>>> feature-branch
```

### **Solve:**

1. Piliin alin ang tama (o pagsamahin)
2. Save file
3. Run:

```bash
git add .
git commit -m "Resolve conflict sa home.php"
```

---

### **Scenario C: Teammate nagsend ng bagong feature (pull request style)**

Kung gumagamit kayo ng branches:

1. Teammate creates branch → pushes
2. Ikaw magre-review
3. Merge to main if approved

Local merge:

```bash
git checkout main
git pull
```

---

### **Scenario D: May teammate na nagkamali ng commit message**

Pwede ayusin locally:

```bash
git commit --amend -m "Corrected message"
```

(*Note: wag gamitin kung pushed na!*)

---

### **Scenario E: Teammate nag-delete ng file**

At gusto mo ibalik:

```bash
git checkout HEAD~1 -- <filename>
```

---

### **Scenario F: Gumawa ng shared feature branch**

Best practice:

```bash
git checkout -b feature-login
```

Work → commit → push:

```bash
git push -u origin feature-login
```

---

### **Scenario G: Auto-update main before merging**

Para iwas conflict, gawin mo lagi:

```bash
git checkout feature-branch
git pull origin main
```

Resolve conflicts → commit → continue.

---

## 9. All Other Useful Real-Life Scenarios

### **Scenario 1: Paglipat ng laptop or PC**

```bash
git clone <repo>
```

Tapos work na agad.

---

### **Scenario 2: Gusto mo makita kung ano nabago**

```bash
git diff
```

---

### **Scenario 3: Gusto mo malaman sino nag-edit ng specific line**

```bash
git blame filename
```

Useful sa debugging.

---

### **Scenario 4: Restore accidentally deleted file (not committed yet)**

```bash
git checkout -- filename
```

---

### **Scenario 5: Create tags for releases**

Halimbawa version 1.0

```bash
git tag v1.0
```

Push tag:

```bash
git push --tags
```

---

### **Scenario 6: Temporarily store edits (stash)**

Kung may urgent na kailangan gawin pero may unfinished work:

```bash
git stash
```

Balikan later:

```bash
git stash pop
```

---

### **Scenario 7: Protect main branch**

Best practice: Huwag mag-commit direct sa main.
Gumawa lagi ng feature branches.

---

### **Scenario 8: Bad commit? Gusto mo i-revert pero ayaw mo i-reset**

```bash
git revert <commit-id>
```

Creates opposite commit (safe for team projects).

---

### **Scenario 9: Clone specific branch only**

```bash
git clone -b branchname <repo>
```

---

## 10. Summary

Real-life workflow (pinakasimple):

```
1. Edit files
2. git add .
3. git commit -m "message"
4. git push
```

Sa team project:

```
1. git pull (lagi bago mag-start)
2. gumawa ng branch
3. commit changes
4. push branch
5. merge sa main
```

Real-life workflow (pinakasimple):

```
1. Edit files
2. git add .
3. git commit -m "message"
4. git push
```

## Owner

[nerfeguno](github.com)

---
Copyright (c) 2025 nerfeguno. All rights reserved.

## License

This project is licensed under the [MIT License](LICENSE.md).
