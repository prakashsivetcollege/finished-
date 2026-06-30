<p align="center">
  <img src="../../vyoma.png" alt="Vyoma Systems" width="200"/>
</p>

# Module 01 — Linux Essentials · Submission

> Fill in the sections below. For each task, paste the exact commands you ran and add a
> screenshot to the `screenshots/` folder, then reference it as shown. Replace the placeholder
> text and image names with your own.

---

## Task 1 — Build a project workspace

### Commands I used

```bash
# Paste the commands you ran here
cd 
mkdir
touch
cat
nano
echo
```

### Screenshot

<!-- Save your screenshot in the screenshots/ folder, e.g. screenshots/task1.png -->
![Task 1 — ls -R output](screenshots/task1.png)

---

## Task 2 — Log hunting

### Commands I used

```bash
# Paste the commands you ran here
grep "ERROR" logfile.txt
grep -c "ERROR" logfile.txt > errors.txt
cat errors.txt
grep -i "WARNING" logfile.txt
```

### Number of ERROR lines found

<!-- Write the count from grep -c here -->
`<3>`

### Screenshot

![Task 2 — grep results](screenshots/task2.png)
