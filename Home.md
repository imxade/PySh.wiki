---

## 🐚 Pysh

**Pysh** is a cross-platform shell and Python REPL hybrid supporting tab completion, pipeline chaining, redirection, and more.

It behaves like a basic shell **and** a live Python interpreter, all in one terminal.

---

## 🔀 Dual Nature

### 🖥 Pysh as a Shell

```shell
$ cd
$ pwd
/home/user

$ echo hi > out
$ tail -f out | head -n 1 | wc
      1       1       3

$ l | grep "p"
Pipfile
Pipfile.lock
pysh

$ cd
$ pwd
C:\Users\User
```

### 🐍 Pysh as Python

```python
$ import os
$ 2 + 2
4

$ l = [i for i in range(3)]
$ l
[0, 1, 2]

$ i = int(input("a: ") + input("b: "))
a: 1
b: 2
$ i
12

$ def hi(): print("hi")
$ hi()
hi
```

---

## ✨ Features

* ✅ <kbd>Ctrl</kbd> + <kbd>D</kbd> to exit
* ✅ Tab completion
* ✅ History persistence
* ✅ Arrow key navigation
* ✅ Shell-style output redirection
* ✅ Pipeline chaining (`|`)
* ✅ Embedded Python REPL
* ✅ Synchronous, no globals
* ✅ Minimal dependencies:

  * `readline` for line-editing (eg: Tab completion)
  * `os` handles shell operations
  * Avoiding `subprocess` was tough

---

## ⚙️ Built-in Shell Commands

| Command   | Description                     |
| --------- | ------------------------------- |
| `cd`      | Change directory                |
| `echo`    | Print                   |
| `exit`    | Exit the shell                  |
| `history` | View shell command history      |
| `pwd`     | Print current working directory |
| `type`    | Show command location            |


## 📦 Install

### 🔧 Option 1: Pip (recommended)

```bash
pip install git+https://codeberg.org/zz/PySh
```

### 📁 Option 2: Manual

* Download [`pysh/script.py`](https://codeberg.org/zz/PySh/src/branch/main/pysh/script.py)
* Double-click to run it, or launch via terminal:

```bash
python pysh/script.py
```

---

## 🤝 Contributions

Contributions, ideas, and pull requests are welcome!

Feel free to open issues for bugs or feature suggestions.

---