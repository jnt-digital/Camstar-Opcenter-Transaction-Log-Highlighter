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

A real log in Notepad++ with the light file:

<p>
  <img src="assets/notepad-log.png" alt="Screenshot of Notepad++ with a transaction log. Each block from Depth to Leaving Depth can be folded at the left side, and keywords, parameters, variables and texts have their own colors." width="100%">
</p>

## Install

1. Save the file for your mode. Open the link, press *Download raw file*:

   | Mode of Notepad++ | File | Name in the menu |
   |---|---|---|
   | Light | [CamstarTranLang.xml](CamstarTranLang.xml) | CAMSTAR |
   | Dark | [CamstarTranLang_DarkMode.xml](CamstarTranLang_DarkMode.xml) | CAMSTARDark |

2. In [Notepad++](https://notepad-plus-plus.org/downloads/) open *Language > User Defined Language > Define your language...*, press *Import...* and choose the file.
3. Close logs that are already open and open them again. A restart is not needed.

Files with the extension `.log` get the colors by themselves. For any other file choose the name in the menu *Language*. Import only one of the two files, because both are for `.log`.

## What you see

| In the log | Helps you to find |
|---|---|
| `Depth:` and `Leaving Depth:` | Where a block starts and ends. You can fold it |
| `CDO:`, `Field:`, `Event:`, `Method:`, `Perform:` | What ran. `Method:` and `Perform:` share one color, the others have their own |
| `Exec:` | The functions of a CLF |
| `Condition =`, `From =`, `To =` and other parameter names | What a function got |
| `CLF::` and `Transaction::` | Variables |
| `EXCEPTION` | The error, red to the end of the line |

## Work with a long log

| You want to | Do this |
|---|---|
| Fold or unfold everything | `Alt+0` or `Alt+Shift+0` |
| Fold or unfold one level, for example level 1 | `Alt+1` or `Alt+Shift+1` |
| Fold or unfold the block at the cursor | `Ctrl+Alt+F` or `Ctrl+Alt+Shift+F` |
| Mark a line, go to the next or the previous mark | `Ctrl+F2`, then `F2` or `Shift+F2` |

A log folded with `Alt+1`. Two blocks are marked with `Ctrl+F2`:

<p>
  <img src="assets/notepad-fold-and-marks.png" alt="Screenshot of Notepad++. Six folded blocks of depth 1, one line each. Two of them have a blue bookmark at the left side." width="100%">
</p>

**Remove the time stamps**, for example to compare two logs: press `Ctrl+H`, choose *Regular expression*, switch on *Wrap around*, leave *Replace with* empty, enter this in *Find what* and press *Replace All*:

```
^\d{14}\.\d{3}\t\d+\t
```

<p>
  <img src="assets/notepad-replace.png" alt="Screenshot of the Replace window. The expression is in Find what, Replace with is empty, Wrap around and Regular expression are on." width="617">
</p>

The same log after it:

<p>
  <img src="assets/notepad-no-time-stamps.png" alt="Screenshot of Notepad++. The lines now start with Depth, Exec or a parameter, without time and thread number." width="100%">
</p>

Do this in a copy of the log, because the times are lost then.

## More tools for transaction logs

The highlighter colors the text. **Camstar Treeview** for Notepad++ and **Opcenter Transaction Log** for VS Code and Cursor show the log as a tree, so you see what ran, in which order, and where it stopped. [JnTTools](https://github.com/jnt-digital/JnTTools) says what they do. The downloads will be there too. They have their own license.

## License

The language files are free under the [GNU General Public License, version 3](LICENSE.txt) or any later version. They need no license file from JNT Digital.

## Questions and problems

Write to [jan.tichy@jnt-digital.net](mailto:jan.tichy@jnt-digital.net). Please do not put a log into a GitHub issue, because everyone can read it and a log can hold customer data.

## About JnT Digital

Your Opcenter Execution Partner. More at [www.jnt-digital.net](https://www.jnt-digital.net).

The tools are not products of Siemens. Siemens, Opcenter and Camstar are names of Siemens or its affiliates and only say what the tools work with.
