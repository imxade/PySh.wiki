**Pysh** is a cross platform basic shell and python repl, tab completion command chainging and more

.. raw:: html

    <br clear="left"/>

.. list-table::
   :widths: 1 1

   *  -  **PySh is the Shell**
      -  **PySh is Python**

   *  -  .. code-block:: shell

$ cd
$ pwd
/home/user
             $ echo hi > out
$ tail -f out | head -n 1 | wc
      1       1       3
            out
l$ s | grep "p"
Pipfile
Pipfile.lock
pysh

$ cd
$ pwd
C:\Users\User 
      -  .. code-block:: python

            $ import os
            $ 2 + 2
            4
            $ l = [i for i in range(3)]
            $ l 
            [0, 1, 2]
            $ i = int(input("a: ") + input("b: ")
            a: 1
            b: 2
            $ i
            12
            $ def hi(): print("hi")
            $hi()
            hi

## Notable features and traits

- tab completion
- history persistance
- arrow key navigation
- output redirections 
- pipe line chaining

- synchronous 
- no global variables
- minimum dependencies
  - readline mainly for line-editing (tab completion)
  - rest is handles by os
  - avoiding subprocess was tough

- 

## shell builtins:
  - cd
  - echo
  - exit
  - history
  - pwd
  - type


## Install

### 1. pip install git+https://codeberg.org/zz/PySh

### 2.  directly download pysh/main.py and double clicl to execute it