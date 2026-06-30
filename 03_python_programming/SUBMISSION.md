<p align="center">
  <img src="../../vyoma.png" alt="Vyoma Systems" width="200"/>
</p>

# Module 03 — Python Programming · Submission

> Fill in the sections below. For each task, paste your code and add a screenshot to the
> `screenshots/` folder, then reference it as shown. Replace the placeholder text and image
> names with your own.

---

## Task 1 — Interactive greeting script

### My code (`greeting.py`)

```python
#
name=input("Enter your name :")
age=int(input("Enter your age :"))
print(f"Hello {name}, welcome to RISC-V training!")
next_year=age +1
print(f"The next year you will be {next_year} years old.")
i=0
for i in range(0,5):
    i=i+1
    print(f"Day {i}")
```

### Screenshot

<!-- Save your screenshot in the screenshots/ folder, e.g. screenshots/task1.png -->
![Task 1 — greeting.py running](screenshots/task1.png)

---

## Task 2 — File word counter

### My code (`wordcount.py`)

```python
# Paste the contents of wordcount.py here
file=open("D:\\Vyoma\\Training_zip\\poem.txt","r")
content=file.read()
lines=len(content.split('\n'))
totalword=len(content.split())
print(f"The number of lines in the file is:{lines}")
print(f"The length of the file is : {totalword}")
file.close()
```

### Result (line and word counts)

<!-- Write the counts your program reported -->
`<8>` lines, `<28>` words

### Screenshot

![Task 2 — wordcount.py output and summary.txt](screenshots/task2.png)
