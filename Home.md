---

# 🐚 Pysh

**Pysh** is a cross-platform shell and Python REPL hybrid supporting tab completion, pipeline chaining, redirection, and more.

It behaves like a basic shell and a live Python interpreter, all in one terminal.

---

## 🔀 Dual Nature

### 🖥 Pysh as a Shell

```sh
$ cd
$ pwd
/home/user

$ echo \
> hi \
> out

$ tail -f out |
> head -n 1 |
> wc
      1       1       3

$ ls | 
> grep "p" &&
> echo "done"
Pipfile
Pipfile.lock
pysh
done
````

---

### 🐍 Pysh as Python

```py
$ import os

$ 2 + 2
4

$ def greet(name):
>     print("Hello", name)
> 
$ greet("World")
Hello World

$ l = [i * i for i in range(input("n: ")]
n: 5
$ l
[0, 1, 4, 9, 16]

$ path = os.path.join(os.getcwd(), "test.txt")
$ path
/home/user/test.txt
```

---

## ✨ Features

* ✅ **Multiline input** with automatic continuation for:

  * Unclosed quotes/brackets
  * Pipes and logic operators
  * Python blocks ending in `:`
* ✅ **Command chaining**: `cmd1 | cmd2 | cmd3`
* ✅ **Logic operations**: `&&`, `||`, `&`
* ✅ **Variable substitution**: `$VAR`, `${VAR}`
* ✅ **Tab completion** for builtins and binaries
* ✅ **Command history** persistence
* ✅ **Redirection support**: `>`, `>>`, `2>`, `&>`
* ✅ **Windows PowerShell** integration (cmdlets + aliases)
* ✅ **REPL with retained Python variables**
* ✅ **Single-process, synchronous execution**
* ✅ **Minimal dependencies**: only `os`, `readline`, `subprocess` (for PowerShell)

---

## ⚙️ Built-in Shell Commands

| Command   | Description                          |
| --------- | ------------------------------------ |
| `cd`      | Change directory                     |
| `echo`    | Print text                           |
| `exit`    | Exit shell                           |
| `pwd`     | Print current working directory      |
| `history` | View or manage command history       |
| `type`    | Identify command type (builtin, bin) |
| `env`     | Show environment variables           |
| `unset`   | Remove environment variables         |

---

## 📦 Installation

### Option 1: Via pip (Recommended)

```bash
pip install git+https://codeberg.org/zz/PySh
```

### Option 2: Manual

- Download *pysh/main.py*
- Double-click to run it, or launch via terminal:

```
python pysh/script.py
```

---


## 🤝 Contributions

Pull requests, suggestions, and issue reports are welcome!

---