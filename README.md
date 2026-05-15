### List existing installed extension:
```
code --list-extensions > extensions.txt
```

### Mac and Linux:
Run this command in your terminal:
```
xargs -L 1 code --install-extension < extensions.txt
```

### Windows (Command Prompt / CMD):
Run this command if you are using the traditional command prompt:
```
for /F %i in (extensions.txt) do code --install-extension %i
```