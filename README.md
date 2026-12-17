# IDE-C-F4HWN-APP
An interpreter and editor for a subset of C for version V7.0.0 of Armel's F4HWN firmware.

## MiniC manual and features

MiniC is an interpreter for a **subset** of C, made to be typed directly on the radio's number keypad. A program can have up to **100 lines** of up to **30 visible characters** each, all in lowercase. The only whitespace that is skipped is the space `" "` (no tabs). MiniC has no comments: `//`, `/* */` and `#` do not exist in programs.

### The language

#### 1. Declaring variables

```c
int a = 5, b, c = a + 1;
```

- The keyword `int`, followed by one or more names separated by commas, ending with `;`.
- **Variable name**: one lowercase letter, and optionally one more letter or digit (2 characters at most). Valid: `a`, `p1`, `ab`. Invalid: `abc` (3 characters).
- Up to **20 names/variables** at a time (the array, if any, does not count; see section 2). Going over 20 is an error.
- `int a = 5;` on a name that **already exists** writes 5 into it (it does not declare a new variable).
- `int a;` (without `=`) on a name that **already exists**, outside a `w(...)`, is an error (there is no point in "redeclaring" without a value). **Inside** a `w(...)` it is allowed, and it resets the variable to 0 on every loop iteration ("an `int` in the body is new each time").
- Values are 32-bit integers with C-style overflow (they wrap around, no error), except for the case below.

#### 2. The array (one per program)

```c
int a[5];
int a[5] = (1, 2, 3, 4, 5);
int n = 5, a[n];
```

The last example declares the size from a variable declared earlier on the same line.

- Only **one array per program** is allowed. Declaring a second array (with any name) is an error.
- Size: a literal number, or the value of an already declared variable **read at that moment** (changing that variable later does not change the array size).
- Maximum size: **96 elements**. If you ask for more, it is cut to 96 without warning.
- Each element stores a signed byte (**-128 to 127**, with C-style overflow), even when declared with `int`.
- With `(v1, v2, ..., vn)` it is initialized with those exact values (there must be exactly as many values as the size). Without that list, the array holds whatever was in that memory (it is not cleared to 0).
- It is declared **only once in the whole program** (like a variable without `=`, but without the exception for `w(...)`): declaring it again, even inside a `w(...)` on another iteration, is an error. Declare it once, outside the loop.
- There are no arrays of arrays (`a[i][j]` does not exist) and no 2D matrices.
- **Using an element**: `a[i]` (read), `a[i] = expr;` (write), and `a[i]++` / `a[i]--` (add or subtract 1; the value it gives is the one from before, as with a variable). The byte wraps around if it goes above 127 or below -128.
- **Index out of range** (negative or too large): no error. It reads or writes element `0` instead, silently. It is always safe (it never touches memory outside the array), but if you use a wrong index you will not get an error message.

#### 3. Assigning / incrementing (variables only, not arrays)

```c
a = expr;
a++;
a--;
```

`a++` and `a--` work as expressions in C: the value they give is the one **before** the add or subtract.

#### 4. Printing

printf(); ---> p();

```c
p("text %d and %d \n", expr1, expr2);
```

- `%d` prints a number (up to **4** per `p(...)` call; a 5th `%d` is an error).
- `\n` prints a line break, `%%` prints a literal `%`.
- There are no other formats (`%s`, `%x`, etc. do not exist) and no other escapes (`\t`, etc.): only `\n`, `\"` and `\\`.
- The number of values after the comma must match the number of `%d` in the text exactly (no more, no less).

#### 4b. Clearing the screen

system("clear"); ---> c();

```
c();
```

Clears **all** of the output shown on the screen (not just one line). It prints nothing. In a branch of `?:` that is not taken, it does nothing.

#### 5. Waiting

sleep(); ---> t();

```c
t(expr);
```

Pauses for a number of milliseconds. Values outside 0–10000 are cut to that range (no error). It can be cut with `EXIT`.

#### 6. Reading a number from the keypad

scanf(); ---> s();

```c
s(a);
```

Pauses the program, shows what has been printed so far, and lets the user type a number with the number keys (it is shown on screen while being typed). When finished, that number is stored in the variable `a`. `a` must exist (declared with `int` before). It is the only way to get data from outside while the program runs. It can be cut with `EXIT`.

#### 7. Comparing and deciding

(expression) ? true : false; 

```c
a == b     a != b     a <= b     a >= b     a < b     a > b
c ? x : y
(a == b) ? a = 1 : b = 1;
```

- Comparisons give `1` (true) or `0` (false). Only **one** comparison is allowed per expression (you cannot chain `a < b < c`).
- The ternary operator `c ? x : y` gives `x` if `c` is not 0, otherwise `y`. The branch that is **not** taken is parsed (for syntax) but **not executed**. If that branch had an assignment, an `a++`, a `p(...)`, a `t(...)`, an `s(...)` or a `c()`, nothing happens with it.
- If a statement is only a ternary, at least one of the two branches must do something (`a = ...`, `a++`, `a--`, `p(`, `t(`, `s(` or `c(`). A ternary that only reads values without doing anything is an error, like any line that does nothing.

#### 8. Loops

while(){} ---> w();

```c
w(c)
  ...body...
;
```

- `w(` must be the first thing on its line.
- The body is the lines that follow, up to a line that is only `;` (it can be on its own line, or after another statement on the same line: `p(1); ;`).
- Up to **4** `w(...)` nested inside each other.
- **2000 iterations in total**, adding up all loops in the whole program (not per loop). Going over is an error.
- A variable declared without `=` inside the body is reset to 0 on every iteration (see section 1).

#### 9. Expressions (arithmetic)

- Numbers: unsigned integers written in the text, from 0 to 2147483647. For negative values, use `-` in front (unary), for example `-5`.
- `+  -  *  /  %  ( )`, variables, array elements (`a[i]`), and the unary `-` sign.
- Everything is 32-bit with C-style overflow (it wraps around, no error), **except** dividing or taking the remainder (`/` or `%`) by 0 when that calculation actually runs. That is an error. (If it is in the branch of a `?:` that is not taken, it does not run and gives no error.)

#### 10. Statements and lines

- Every statement ends with `;`. Several statements can share a line.
- A blank line is ignored.
- Every statement must **do something**: assign a variable or an array element, `a++`/`a--`, or be `p(`, `t(`, `s(` or `c(`. A line that only computes a value and discards it (for example `5;` alone, or `a;` alone) is an error.
- The keywords (`p`, `t`, `s`, `c`, `w`) need the `(` right next to them, with no space (`p (1)` does not work; it must be `p(1)`). `int` needs at least one space before the name.

### The radio keypad as an editor

| Key | Function |
|---|---|
| `0`..`9` | Multitap, like an old phone (see the table below). `0` is also backspace (deletes the last character, or undoes one step of the multitap cycle if pressed quickly). |
| `*` | Inserts a space. |
| `UP` / `DOWN` | Moves to another line. |
| `F + UP` | Moves the cursor right. |
| `F + DOWN` | Moves the cursor left. |
| `F + F` | Deletes the whole current line. |
| `F + 1`..`F + 7` | Text shortcuts (see the table below). |
| `MENU` | Runs the program. |
| `EXIT` | Leaves the output screen (back to the editor), or leaves the app (with a second `EXIT`). It also cuts a `t()` or `s()` that is waiting. |

Multitap cycle per key (pressing the same key several times in a row cycles through these characters, in this order):

| Key | Characters |
|---|---|
| `1` | `1 0 ; ( ) = + - * / % " , < > ! ? : \ [ ]` |
| `2` | `a b c 2` |
| `3` | `d e f 3` |
| `4` | `g h i 4` |
| `5` | `j k l 5` |
| `6` | `m n o 6` |
| `7` | `p q r s 7` |
| `8` | `t u v 8` |
| `9` | `w x y z 9` |

`F + number` shortcuts:

| Combination | Inserts |
|---|---|
| `F + 1` | `int ` |
| `F + 2` | `p("%d",);` |
| `F + 3` | `w();` |
| `F + 4` | `\n` |
| `F + 5` | `t(` |
| `F + 6` | `t();` |
| `F + 7` | `s();` |

### Screen

The radio screen is **128 × 64 pixels**. In the editor it shows 8 lines of code. The output screen shows **7 lines** of text, up to 30 characters each. Text beyond line 7 is not visible, and this screen has no scrolling. For programs that print more than 7 lines, use `c();` between parts of the program.

### General limits

| Limit | Value |
|---|---|
| Program lines | 100 |
| Characters per line (visible) | 30 |
| Variables + the array (the array does not count) | 20 |
| Maximum array size | 96 bytes |
| Nested `w(...)` | 4 |
| Loop iterations in total (whole program) | 2000 |
| `%d` per `p(...)` | 4 |
| `t(...)` | 0–10000 ms (cut to that range) |
| Output text (everything printed) | 211 bytes |
| Visible output lines on screen | 7 (no scrolling) |

#### FAQ (Technical Limits)

> **Q: Why is the program limited to 100 lines?**  
> **A:** Each program line uses 31 bytes of the radio's stack (the working memory of the program). The radio has 16 KB of RAM, and 100 lines leave about 280 bytes free in the worst case measured. During testing, 255 lines made the radio show a `STACK OVERFLOW` error, so the limit was set far below that.

> **Q: Why can't I save my program on the radio?**  
> **A:** Overlay apps only have **16 bytes** of saved settings. A 100-line program is about 3 KB of text, so it does not fit. There is a second reason: while an app runs, the firmware does not allow writing the main external flash. The app runs from the same RAM buffer that is used as the flash cache, so a write would overwrite the running code.  
> **Workaround:** keep your programs in a text file on your PC and type them into the radio with the PC macro tool (MiniC Typer).

> **Q: Why are the functions named `p()`, `s()`, `w()` and `c()`?**  
> **A:** To save space. Each line has only 30 characters, and short names let you fit more code in each line and save bytes of the 4 KB. `p()` prints, `s()` reads input, `w()` is the while loop and `c()` clears the output.

> **Q: Why is there no format text in `s(a)` like `s("%d", a)`?**  
> **A:** MiniC only has `int` variables, so the type is always the same. Dropping the format text saved bytes.

> **Q: Why does the program have only one array?**  
> **A:** More arrays cost more bytes in the interpreter. Allowing only one array saved 32 bytes. For the same reason, `a[i]++` and `a[i]--` were removed, which saved 12 more bytes. Write `a[i] = a[i] + 1` instead.

> **Q: What happens if an array index is out of range?**  
> **A:** Nothing visible. The program does not stop with an error. It keeps running with a value taken from the array (element 0 in the current build). This saved 12 bytes, so check your indexes yourself.

> **Q: Why does the output show only 7 lines, with no scroll?**  
> **A:** The output area is small and does not scroll. Use `c();` to clear it before printing the next part.

### Errors

| Message | Cause |
|---|---|
| missing ';' at the end of the line | you did not close the statement |
| unrecognized syntax | something does not match the grammar above |
| undeclared variable (use int) | you used a name without declaring it with `int` first |
| variable already declared | you redeclared without `=`, or a second array, outside what is allowed |
| division by zero | `/` or `%` by 0 in a calculation that does run |
| number greater than 2147483647 | a literal went over the maximum |
| unclosed quotes | the closing `"` in `p(...)` is missing |
| missing or extra values for %d | the `%d` in the text do not match the values given, or the array initialization has too few or too many values |
| missing ')' | a closing parenthesis is missing |
| invalid name: a letter, then a letter or digit | a variable or array name is malformed (more than 2 characters, etc.) |
| extra text after ';' | something else is on the line after where the statement should end |
| escape or format not supported | you used `%x`, `\t`, etc. (they do not exist) |
| more than 4 open w( or more than 2000 iterations | see the loops section |
| cut with EXIT during a pause | EXIT was pressed during a `t(...)` or `s(...)` |
| more than 20 variables at once | see the variables section |

### Differences from normal C

| Normal C | MiniC |
|---|---|
| `#include <stdio.h>`, libraries | Do not exist. There are only 5 commands: `p()`, `t()`, `s()`, `w()` and `c()` (see below). |
| `scanf("%d", &a);` | `s(a);` — no `&`, no format. |
| `printf` with `%s`, `%x`, `%f`, `\t`... | `p()` only accepts `%d` (up to 4 per call), and the escapes `\n`, `\"`, `\\`, `%%`. |
| `for`, `do...while` | Do not exist. Only `while`, written `w(cond) ... ;` (the `;` only closes the body). |
| Long variable names | At most **2 characters** (one letter, and optionally another letter or digit). |
| `int`, `float`, `char`, `long`... | Only one type: a 32-bit integer with C-style overflow. The array is the only exception (it stores 8-bit bytes). |
| Multidimensional arrays, `malloc` | Do not exist. There is **one array** per program, one-dimensional, fixed size, multidimensional arrays can be recreated using "array arithmetic" similar to pointer arithmetic.|
| Pointers | Do not exist. |
| User-defined functions | Do not exist. The program is linear; `while` and `?:` are the only flow control. |
| `a[i]++` | Works like a variable: `a[i]++;` and `a[i]--;`. |
| Array index out of range → crash or undefined behavior | Never: it is quietly redirected to element `0` (always memory-safe). |
| Compile and run on the PC | It is "compiled" (interpreted) in real time on the radio, with strict limits on lines, characters, variables and loop iterations. |

### (Optional) MiniC Typer: write the code from the PC

Typing on the radio's keypad is slow, because the keys use multitap (like an old phone). This repository includes "**MiniC Typer**"!, a desktop app written in C/GTK3. It translates the code you write on the PC into the corresponding keypad sequence, including the F+1..F+7 shortcuts and the multitap cycle of each key, and types it into the window that has focus.

It also estimates the remaining time, updates that estimate when you change **Speed**, shows a notification such as **“Come back in X seconds”**, and plays a short sound when sending finishes successfully.

#### Linux (Debian / Ubuntu / Zorin OS + X11)

1. Install the dependencies:

```bash
sudo apt install build-essential libgtk-3-dev libx11-dev libxtst-dev
```

`notify-send` is optional and can be installed to enable desktop notifications:

```bash
sudo apt install libnotify-bin
```

2. Build:

```bash
gcc -O2 -Wall -Wextra $(pkg-config --cflags gtk+-3.0) minic_macro.c -o minic_macro $(pkg-config --libs gtk+-3.0) -lX11 -lXtst -lpthread
```

3. Run:

```bash
./minic_macro
```

Write or paste your MiniC code in the text box and check the preview (wrapped to 30 columns / 100 lines). Give focus to the window where you want the text typed (for example, a terminal with a simulator). Then press **Send now** or the global shortcut (default `Ctrl+Alt+R`). You have 4 seconds to switch windows. Pressing the same shortcut again, or the button, cancels the send. The shortcut can be changed with the **Change...** button.

The remaining-time estimate is recalculated while sending. Increasing **Speed** makes the estimated time shorter; decreasing it makes the estimate longer. A speed of **1.5x or 2x** is the sweet spot for typing; at higher speeds, the bench app may make errors when recording keystrokes.

> This tool does not replace typing on the radio. It helps you prepare and check the code on a large screen before (or while) you type it on the real keypad. The Linux version requires an **X11/Xorg** session; it does not inject keystrokes in a native Wayland session.

#### Windows 10/11

The Windows version uses GTK3 and the native Windows keyboard API. To build it, use **MSYS2 UCRT64**:

1. Install MSYS2 from <https://www.msys2.org/>.
2. Open **MSYS2 UCRT64** (not the MSYS terminal).
3. Install the compiler and GTK3:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-gtk3 mingw-w64-ucrt-x86_64-pkgconf
```

4. Build the Windows version:

```bash
gcc -O2 -Wall -Wextra $(pkg-config --cflags gtk+-3.0) minic_macro_windows.c -o minic_macro.exe $(pkg-config --libs gtk+-3.0) -lpthread -lshell32 -luser32
```

Or, from the project folder, run the included build script:

```bash
./build_windows.sh
```

5. Run:

```bash
./minic_macro.exe
```

Windows may need the GTK3 runtime DLLs available on `PATH`. With the standard MSYS2 installation, you can launch the program from UCRT64 or add `C:\msys64\ucrt64\bin` to `PATH`.

The Windows source and build instructions are provided, but the `.exe` must be compiled on a Windows/MSYS2 environment.

#### Intended use

This tool is intended for use with the [uvk1-app-bench simulator](https://dobrishinov.github.io/uvk1-app-bench/web/). You can also use it with another focused window that accepts the simulated keypad sequence.

## Examples

All examples below were typed using the **MiniC Typer** macro and [uvk1-app-bench](https://dobrishinov.github.io/uvk1-app-bench/web/) simulator (Reducing the speed makes it less prone to errors).

### Hello, sum

```c
int a=0,b=0;
a=5;
b=a+3;
p("b=%d \n",b);
```

**Typing via macro:**

![Typing sum example with MiniC Typer](sum.gif)

**Output (`b=8`):**

![Output of sum example on radio screen](sum.png)


### While + array

```c
int i=0,s=0,a[5]=(1,2,3,4,5);
w(i<5)
s=s+a[i];
i++;
;
p("sum=%d \n",s);
```

**Typing via macro:**

![Typing while + array example with MiniC Typer](while-array.gif)

**Output (`sum=15`):**

![Output of while + array example on radio screen](while-array.png)

### Ternary

```c
int a=4,b=0;
(a%2==0)?b=1:b=2;
p("b=%d \n",b);
```

**Typing via macro:**

![Typing ternary example with MiniC Typer](ternary.gif)

**Output (`b=1`):**

![Output of ternary example on radio screen](ternary.png)

### Reading a number with s()

```c
int a=0,b=0;
s(a);
b=a*2;
p("b=%d \n",b);
```

**Typing via macro:**

![Typing input example with MiniC Typer](input.gif)

**Output (typing `7` -> `b=14`):**

![Output of input example typing 7 on radio screen](input7.gif)

### Full example (array + while + ternary + print)

```c
int i=0;
int a[5]=(1,2,3,4,5),p1=0;
w(i<5)
(a[i]%2==0)?p1=p1+1:p1=p1;
i++;
;
p("even=%d \n",p1);
```

**Typing via macro:**

![Typing full example with MiniC Typer](full-example.gif)

**Output (`even=2`):**

![Output of full example on radio screen](full-example.png)

## Requirements

MiniC runs as an external application (Overlay App). It uses the radio's screen and keypad as a text editor and console.

**The app was built and tested on the Quansheng UV-K5 (8) radio with F4HWN firmware V7.0.0. I do not guarantee it works on other Quansheng models.**

## How to install?

There are two ways:

### 1) Precompiled file

1. Download "MiniC.zip" (it contains "IDE C.app") and extract it.
2. Open the web installer: [UVStudio Apps](https://armel.github.io/uvstudio/#apps).
3. Connect your radio to the PC with the programming cable. **The radio must be on in its normal mode.**
4. On the page, go to **"App file (.app) / Choose file"** and select "IDE C.app".
5. Choose the memory *slot* where you want to install the app.
6. Press the **Install** button.

### 2) Build from source

To change the code or build the app yourself, you need the ARM build tools (`arm-none-eabi-gcc`).

1. Set up the environment for your operating system:

**Linux (Debian / Ubuntu / Zorin OS / Mint):**
```Bash
sudo apt update
sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi
```

**Linux (Arch / Manjaro):**

```Bash
sudo pacman -S arm-none-eabi-gcc arm-none-eabi-binutils
```

**Linux (Fedora):**

```Bash
sudo dnf install arm-none-eabi-gcc-cs arm-none-eabi-binutils
```

**macOS:**
Requires Homebrew.

```Bash
brew install arm-none-eabi-gcc
```

**Windows:**

The build uses a bash script (build.sh), so the easiest way on Windows is WSL (Windows Subsystem for Linux) with Ubuntu. Then run the Debian/Ubuntu commands above.

2. Build the app

Download the firmware source code from [releases (v7.0.0)](https://github.com/armel/uv-k1-k5v3-firmware-custom/archive/refs/tags/v7.0.0.zip).

Copy the `minic` folder of this project (with `cinterp_core.c`, `cinterp_core.h`, `minic_app.c`, `gen_minic_assets.py`, `app.ld` and `build.sh`) into the firmware's apps folder:

```
.../uv-k1-k5v3-firmware-custom-7.0.0/App/apps/minic
```

Open a terminal in that folder and make the script executable:

```Bash
chmod +x build.sh
```

Run the build script:

```Bash
./build.sh
```

If everything works, you will see something like:

```
✅ IDE C         code 4028 B, RAM   64 B, total 4092 of 4096 B  assets 1120 B  [-Os, LTO=1] -> IDE C.app
🧱 stack        largest frame app_main 3600 B, all frames <= 3976 B (upper bound), firmware room 4884 B
```

The `stack` line is an estimate of the stack use (it is not an error). If the total goes over 4096 B, the script does not produce the `.app`.

Now you can install it with Method 1.

## License

This project is distributed under the **BSD 2-Clause** license. See the [LICENSE](LICENSE) file for the full terms.

## About

MiniC is an interpreter for a subset of C, made to be typed directly on the number keypad, as an external app for Armel's F4HWN firmware.

### Topics

`f4hwn` `quansheng-uv-k5` `overlay-app` `c-interpreter`
