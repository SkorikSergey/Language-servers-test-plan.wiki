### Preconditions:

1. Create workspace from the Python stack, with **console-python3-simple** project.
2. Enable Python language server in the Installers tab and start the workspace.
3. Create "**calc.py**" file with content:
``` python
import module.py

var2 = module.add(100, 200)

```
4. Create “**towers.py**” file with content:
``` python
def towers(i, start, finish, middle):
    if i > 0:
        towers(i-1, start, middle, finish)
        print('move disk from ', start, ' to ', finish)
        towers  ( i-1, middle, finish, start   )

towers  ( 5, 'X', 'Z', 'Y'      )
```
5. Create "**main.py**" with content:
``` python

class MyClass:
    var = 1
    variable = "variable"

    def function(self):
        print("This is a message inside the class.")


def add(a, b):
    return a + b
```

* **Language server initialization**

1. From the project open "main.py" file and check ``` [INFO ] [.a.l.LanguageServerInitializer 129]  - Finished language servers initialization, file path '/console-python3-simple/main.py' ``` message in the **dev-machine** console.

* **Autocomplete feature**
1. Open "main.py".
2. In the last line type code fragment like myobjectx = MyClass().
3. Press enter, type "myobjectx." and than ctrl+space. Make sure that function, var and variable fields are available from the class in the proposal menu.

* **Find definition feature**
1. Open "calc.py".
2. Set cursor to add function in line 9  and invoke Assistant -> Find Definition. The "main.py" file should be opened and function add should be selected.
3. Close the "main.py" file. And repeat previous step using F4 key instead of Assistant -> Find Definition invocation.

* **Code validation feature, Comment line, Hover**
1. Open "calc.py".
2. Add an error in the print command and check that error marker is appeared. Click on error marker - the proposal widget should be show invalid syntax message. 
3. Restore content. Error marker should disappear.
4. Add empty line in the end of file. Make sure that warning marker with message: ``` W293 blank line contains whitespace ``` is present.
5. TODO check Comment line and Hover features.

* **Format code feature**
1. Open "towers.py".
2. Select all text on line 7.
3. Start **Format** option from context menu;
4. Check that the file content after formatting selected code is:
```python
def towers(i, start, finish, middle):
    if i > 0:
        towers(i-1, start, middle, finish)
        print('move disk from ', start, ' to ', finish)
        towers  ( i-1, middle, finish, start   )


towers(5, 'X', 'Z', 'Y')

```
5. Click anywhere is file to unselect text and start **Format** option from context menu again.
4. Check that the file content after full file formatting is:
```python
def towers(i, start, finish, middle):
    if i > 0:
        towers(i-1, start, middle, finish)
        print('move disk from ', start, ' to ', finish)
        towers(i-1, middle, finish, start)


towers(5, 'X', 'Z', 'Y')

```

**Rename**
1. Open "main.py".
2. Select variable.
3. Start **Rename** feature by **Ctrl+F6** or from menu.
4. Type new variable name.
5. Check that the variable name was changed.

**Find References**

**Signature Help**

**Go To Symbol**

**Find Project Symbol**