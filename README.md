# Transaction Log Highlighter

<p>
  <img src="assets/banner.png" alt="JnT Digital. Transaction Log Highlighter, colors for Opcenter Execution logs in Notepad++." width="100%">
</p>

Two language files for Notepad++ that color and fold the transaction logs of Opcenter Execution (formerly Camstar). One is for the light mode, one for the dark mode.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/log-colors-dark.png">
    <img src="assets/log-colors-light.png" alt="The same nine lines of an invented log twice. Left in one color, right with colors for Depth, CDO, Field, Event, Method, Exec and the exception." width="100%">
  </picture>
</p>

## Install

1. Save the file for your mode. Open the link, press *Download raw file*:

   | Mode of Notepad++ | File | Name in the menu |
   |---|---|---|
   | Light | [CamstarTranLang.xml](CamstarTranLang.xml) | CAMSTAR |
   | Dark | [CamstarTranLang_DarkMode.xml](CamstarTranLang_DarkMode.xml) | CAMSTARDark |

2. In [Notepad++](https://notepad-plus-plus.org/downloads/) open *Language > User Defined Language > Define your language...*, press *Import...* and choose the file.
3. Restart Notepad++.

Files with the extension `.log` get the colors by themselves. For any other file choose the name in the menu *Language*. Import only one of the two files, because both are for `.log`.

## What you see

| In the log | Helps you to find |
|---|---|
| `Depth:` and `Leaving Depth:` | Where a block starts and ends. You can fold it |
| `CDO:`, `Field:`, `Event:`, `Method:`, `Perform:` | What ran, each kind in its own color |
| `Exec:` | The functions of a CLF |
| `CLF::` and `Transaction::` | Variables |
| `EXCEPTION` | The error, red to the end of the line |

## Work with a long log

| You want to | Do this |
|---|---|
| Fold or unfold everything | `Alt+0` or `Alt+Shift+0` |
| Fold or unfold one level, for example level 1 | `Alt+1` or `Alt+Shift+1` |
| Mark a line, go to the next or the previous mark | `Ctrl+F2`, then `F2` or `Shift+F2` |
| Get the parameter names of the functions while you type | *Settings > Preferences > Auto-Completion*, choose *Function and word completion* |

**Remove the time stamps**, for example to compare two logs: press `Ctrl+H`, choose *Regular expression*, leave *Replace with* empty and search for:

```
^\d{14}\.\d{3}\t\d+\t
```

Do this in a copy of the log, because the times are lost then.

## More tools for transaction logs

The highlighter colors the text. **Camstar Treeview** for Notepad++ and **Opcenter Transaction Log** for VS Code and Cursor show the log as a tree, so you see what ran, in which order, and where it stopped. [JnTTools](https://github.com/jnt-digital/JnTTools) says what they do and when you can download them. They have their own license.

## License

The language files are free under the [GNU General Public License, version 3](LICENSE.txt). They need no license file from JNT Digital.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not put a log into a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
