### Preconditions:

1. Create workspace from the **.NET** stack with **.NET** project.
2. Enable **C#** language server in the **Installers** tab and start the workspace.
3. Create "****" file with content:
``` 


```

### Testing process

* **Language server initialization**
1. From the project open "Program.cs" file.
2. Check ```Finished language servers initialization, file path '/dotnet-web-simple/Program.cs'``` message in the **dev-machine** console.

* **Autocomplete feature**
1. Open "Program.cs" file.
2. Create a new line on line 10.
3. Add `fmt.P` code and launch autocomplete by Ctrl+Space.
4. Check that proposal `Printf`is present.
5. Delete created line.

* **Find definition feature**
1. Open "" file.
2. Set cursor to 12:5 position and invoke **Assistant** -> **Find Definition**. The "print.go" file should be opened and function `Print` should be selected.
3. Close the `print.go` file. And repeat previous step using F4 key instead of **Assistant** -> **Find Definition** invocation.

* **Code validation feature, Comment line**
1. Open "Program.cs" file.
2. Move cursor in **1:1** position.
3. Type `p` symbol there and check that error marker is appeared. Click on error marker - the proposal widget should be show ```expected 'package', found 'IDENT' ppackage``` message. 
4. Restore content. Error marker should disappear.
5. Move cursor in line 1 position and comment this line by **Ctrl**+**/** buttons.
6. Check that text in line 3 was changed from ```package main``` to ```//package main```.
7. Uncomment this line by **Ctrl**+**/** buttons.

* **Hover feature**
1. Open "Program.cs" file.
2. Move mouse pointer on position **12:15**
3. Wait hover popup is appeared with text ```const COLOR_YELLOW string = "\x1b[33;1m "```.

**Rename**
1. Open "Program.cs" file.
2. Select "n" variable in line **10**.
3. Start **Rename** feature by **Shift**+**F6** or from **Assistant** menu.
4. Type new variable name.
5. Check that the variable name was changed.

**Signature Help**
1. Open "Program.cs" file.
2. Type ```hanoi``` on line 24.
3. Type '(' symbol and wait for hover popup with ```hanoi(n int, a, b, c string)``` text.
4. Delete added line.

**Go To Symbol**
1. Open "Program.cs" file.
2. Start **Go To Symbol** feature by **Ctrl**+**F12** buttons or from **Assistant** menu.
3. Wait for **Go To Symbol** form is opened with next lines:
```
main symbols(4)
count
hanoi
main
```
4. Click on any of them and check that it correctly selected in file.