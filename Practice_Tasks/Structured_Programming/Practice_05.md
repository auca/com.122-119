Introduction to Programming, Practice #5
========================================

## Developer Tools

* [Visual Studio Code](https://code.visualstudio.com/download)
* [Git SCM](https://git-scm.com/downloads)

## raylib

The graphics tasks use the raylib library. The raylib C library enables you to create interactive, cross-platform, hardware-accelerated graphical applications using structured and procedural code.

You don't need to install raylib separately. CMake downloads it (about 53 MB) and builds it automatically the first time the project is configured, so the first configuration needs an Internet connection and may take a few minutes.

If you are unable to build the project and get the test program to display at least a window, please schedule an office hours session with your instructors to resolve any installation issues related to the software described in this requirements document. Do not delay such meetings; failure to prepare a development environment on time will be reflected in the academic evaluation for this lab.

### Step 0: OS-based Preparations

* On Windows and macOS, no additional software is needed.
* On GNU/Linux, first install the X11 and OpenGL development libraries. On Debian-based distributions, run `sudo apt install libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libgl1-mesa-dev`. Note that the names of the packages may differ slightly depending on the package manager and its repositories used. Refer to the documentation of your GNU/Linux distribution for more information.

Additional packages may be required, depending on the specific version of your operating system and its configuration. Follow any suggestions provided by the software and libraries during installation.

### Step 1: Configure the Project

* Open the repository in VS Code and wait for CMake to finish configuring the project, which includes downloading and building raylib.
* After the first configuration, open the Command Palette (`Ctrl+Shift+P` on Windows and GNU/Linux, `Cmd+Shift+P` on macOS) and run `Developer: Reload Window` so that IntelliSense can find `raylib.h`.

### Step 2: Link raylib to a Program

* To enable the library for a particular lab or homework executable, you have to configure the linker to attach the compiled library to your code. For that, after every `add_executable(<executable-name> <path-to-source-file>)` line of a task with graphics, add the following line:

    ```cmake
    target_link_libraries(<executable-name> PRIVATE raylib)
    ```

Don't forget to replace `<executable-name>` and `<path-to-source-file>` with the correct values. The starter `CMakeLists.txt` already does this for Problem #4.

---

## Important Notes

The checkpoint will be graded based on your programs' output, the correctness of your repository structure, and the style of your code. You may receive a lower grade if your program's output does not exactly match the expected output (incorrect characters, extra spaces or newlines, or an incorrectly computed result). Please check your code and output before submitting your work to GitHub or Moodle. Ensure your program's output matches the specified output on this page. End the final line of your own program's output with a newline (`\n`). For textbook examples assigned for retyping, keep the output exactly as the book's program prints it, even where the book's sample run differs, unless a course grading note explicitly specifies a difference. Format real numbers using the number of decimal places specified in the sample output.

Ensure your code style is consistent: indent code properly, separate logical blocks with a blank line, and use variable names that follow a consistent naming style and concisely describe the data they store. The code style for all files must conform to the configuration in `.clang-format`. By default, `.clang-format` is set to the WebKit style; see the [WebKit Code Style Guidelines](https://webkit.org/code-style-guidelines) for details. If you prefer a different style, update `.clang-format` accordingly. Ensure that your source files adhere to the selected style. If you receive the error `The file is not formatted consistently with the '.clang-format' configuration.` from the grader, it means your code does not match the style specified in `.clang-format`. Format your source code manually or use VS Code's `Format Document` command (`Shift+Alt+F` on Windows, `Shift+Option+F` on macOS, `Ctrl+Shift+I` on GNU/Linux). However, we recommend starting with manual formatting to build good programming habits.

Use the file and directory names shown in the Expected Repository Structure section, and keep your repository free of unrelated files and code. When a task requires a particular function, base your solution on that function, even if you know a better approach. Your programs must also run without memory errors or undefined behavior; any such error detected by the grader will cause the automated checks to fail.

Graphics tasks are evaluated manually. Check that the grader produces screenshots showing the required graphical content. These artifacts are available from the GitHub Actions run for your instructor to review.

If anything in the requirements is unclear or you need help with a task, contact your practice instructor.

---

## Lab Tasks

Complete the following programming exercises with your lab instructor or on your own.

### Problem #1: Sum of Digits

Create a program that reads an integer from standard input and calculates the sum of all its digits.

You must use a `while` loop for this task. Use the `abs` function from the `cstdlib` header to obtain the absolute value of the integer.

#### Course Grading Notes

The input is in the signed 32-bit integer range, including -2147483648. Convert it to `long long` before taking its absolute value so its positive magnitude is representable.

#### Sample Input and Output

```
Enter an integer: 6427572
The sum of all digits is 33.

```

```
Enter an integer: -784
The sum of all digits is 19.

```

### Problem #2: Arithmetic Mean

Create an application that calculates the arithmetic mean of a list of grades (ranging from one to five). All grades should be read as integers from standard input, one at a time. Format the output to one decimal place. A zero value should be considered the end of input and should not be included in the calculation.

You must use a `do...while` loop for this task. You do not need to check whether the input is within the range of 0 to 5, as we guarantee that all grades will fall within this specified range for this task.

#### Sample Input and Output

```
Enter the next grade or '0' to exit: 3
Enter the next grade or '0' to exit: 4
Enter the next grade or '0' to exit: 2
Enter the next grade or '0' to exit: 5
Enter the next grade or '0' to exit: 0
The arithmetic mean is 3.5

```

```
Enter the next grade or '0' to exit: 5
Enter the next grade or '0' to exit: 5
Enter the next grade or '0' to exit: 4
Enter the next grade or '0' to exit: 4
Enter the next grade or '0' to exit: 0
The arithmetic mean is 4.5

```

```
Enter the next grade or '0' to exit: 0
Nothing to calculate

```

### Problem #3: Simple Math Test

Create a program that generates tests to assess students' ability to add numbers. The program should print each test with random operands on a separate line, read each answer from the student, and provide statistics at the end, showing the number of correct and incorrect answers.

Begin with a solution using a `while` loop. Comment it out, then write a solution using a `for` loop. The number of tests is guaranteed to be an integer greater than or equal to 0.

Use `srand` from `cstdlib` to seed the random number generator with `42` before generating any random numbers. The examples below may use a different seed, so their random results may differ from those of your program. The operands must be integers in the range $[-20, 20]$.

#### Course Grading Notes

For each question, generate the first operand and then the second using these expressions inside the loop:

```c++
const int num1 = static_cast<int>(-20 + (static_cast<float>(std::rand()) / static_cast<float>(RAND_MAX)) * 40);
const int num2 = static_cast<int>(-20 + (static_cast<float>(std::rand()) / static_cast<float>(RAND_MAX)) * 40);
```

The conversion to `int` happens after the complete floating-point expression has been evaluated. Do not replace this calculation with a modulo-based formula or make additional random-number calls.

The reference environment for deterministic random output is Ubuntu 26.04 LTS on x86-64, using the GNU C Library (glibc) 2.43. Follow the exact seed, generation formula, and order of calls specified here. The same seed can produce different sequences on macOS, Windows, or a different C library.

#### Sample Input and Output

```
Number of tests? 3
5 + 3 = 8
4 + 2 = 5
-3 + 11 = 9
Number of correct answers: 1
Number of incorrect answers: 2

```

```
Number of tests? 2
-2 + 1 = -1
2 + -1 = 1
Number of correct answers: 2
Number of incorrect answers: 0

```

### Problem #4: Circles

Create a raylib application that draws multiple circles of random sizes, at random coordinates, and in random colors. The number of circles, predetermined by you, should be stored as a constant in your code. The resolution of the window should be 800x450 pixels.

You have some artistic liberty in this task. You may choose the number of circles as well as their minimum and maximum radius.

#### Sample

![Random Circles](https://i.imgur.com/xEHP8Jy.png)

### Problem #5: Gradient

Create a raylib application that draws a series of circles in varying shades of red, centered on the screen (as shown in the screenshot below). The number of circles, chosen by you, should be stored as a constant in your code. This number should be sufficient to achieve a visual effect similar to the one in the picture below. The resolution of the window should be 800x450 pixels.

#### Sample

![Gradient](https://i.imgur.com/70XUgkS.png)

---

## Homework

Read Chapter 5 of Introduction to C++ Programming, 3rd Edition, by Y. Daniel Liang.

Read, try to understand, and rewrite the following code examples from Chapter 5 as they are:

  1. `TestBreak.cpp` (name your file `problem06.cpp`)
  2. `TestContinue.cpp` (name your file `problem07.cpp`)
  3. `MultiplicationTable.cpp` (name your file `problem08.cpp`)
  4. `TestPalindrome.cpp` (name your file `problem09.cpp`)
  5. `PrimeNumber.cpp` (name your file `problem10.cpp`)

While you can copy and paste the code from the book, it is highly recommended to avoid doing so. Instead, try retyping the code yourself for educational purposes: compile it, run it, and evaluate the flow of execution in a debugger. This practice will help prepare you for the final exam.

---

## Expected Repository Structure

Upon completion of all assignments, your repository should have the following solution files. This is an abbreviated view; keep the existing project configuration and grader files as well:

```
. (.idea, .vscode, .gitignore, .clang-format, CMakeLists.txt, Readme.md)
├── problem01.cpp
├── problem02.cpp
├── problem03.cpp
├── problem04.cpp
├── problem05.cpp
├── problem06.cpp
├── problem07.cpp
├── problem08.cpp
├── problem09.cpp
└── problem10.cpp
```

If your solution files are named incorrectly, you will be penalized.

---

## Documentation

### C++

* `iostream`: <https://en.cppreference.com/w/cpp/header/iostream>
* `iomanip`: <https://en.cppreference.com/w/cpp/header/iomanip>
* `cmath`: <https://en.cppreference.com/w/cpp/header/cmath>
* `const`: <https://en.cppreference.com/w/cpp/language/cv.html>
* `constexpr`: <https://en.cppreference.com/w/cpp/language/constexpr.html>
* `math constants`: <https://en.cppreference.com/w/cpp/numeric/constants.html>
* `static_cast`: <https://en.cppreference.com/w/cpp/language/static_cast.html>
* `if`: <https://en.cppreference.com/w/cpp/language/if>
* `operators`: <https://en.cppreference.com/w/cpp/language/operator_precedence>
* `switch`: <https://en.cppreference.com/w/cpp/language/switch>
* `srand`: <https://en.cppreference.com/w/cpp/numeric/random/srand>
* `rand`: <https://en.cppreference.com/w/cpp/numeric/random/rand>
* `cctype`: <https://en.cppreference.com/w/cpp/header/cctype>
* `while`: <https://en.cppreference.com/w/cpp/language/while>
* `do...while`: <https://en.cppreference.com/w/cpp/language/do>
* `for`: <https://en.cppreference.com/w/cpp/language/for>
* `continue`: <https://en.cppreference.com/w/cpp/language/continue>
* `break`: <https://en.cppreference.com/w/cpp/language/break>

### raylib

* Wiki: <https://github.com/raysan5/raylib/wiki>
* Cheatsheet: <https://www.raylib.com/cheatsheet/cheatsheet.html>
* Examples: <https://www.raylib.com/examples.html>
