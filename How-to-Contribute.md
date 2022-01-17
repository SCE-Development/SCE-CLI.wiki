Want to help out? Hooray 🎉!! Here is a quick guide on what to know and how to development workflow 👩‍💻 👨‍💻.

### Prerequisites 🧰
At the minimum, you should know...
- [ ] How to declare a variable in python
- [ ] How to declare a function in python
- [ ] How the `subprocess` library works in python. If you don't follow along [here](https://youtu.be/2Fp1N6dof0Y)
- [ ] How the `argparse` library works in python. If you don't follow along [here](https://youtu.be/cdblJqEUDNo) 

### Contributing on Windows 🪟
In the *How does this tool work on Windows?* section of the wiki ([link](https://github.com/SCE-Development/SCE-CLI/wiki/How-does-this-tool-work%3F#how-does-this-work-on-windows)). We explained that the tool compiles itself into a binary to be accessible in the command line. This means that to reflect any changes you make, you need to recompile it every time. This can slow down development, so its better to run the tool while you are working on it with:
```
py sce.py <args>
```

### Contributing on Unix (Mac and Linux) 🍎 🐧
Because the tool is stored as an alias, any changes you make will be instantly reflected with the `sce` command. Therefore running the tool while developing can be done the usual way:\

```
sce <args>
```
