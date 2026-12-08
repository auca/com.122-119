Introduction to Programming, Practice #6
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

Don't forget to replace `<executable-name>` and `<path-to-source-file>` with the correct values. The starter `CMakeLists.txt` already does this for Problem #5.

---

## Important Notes

The checkpoint will be graded based on your programs' output, the correctness of your repository structure, and the style of your code. You may receive a lower grade if your program's output does not exactly match the expected output (incorrect characters, extra spaces or newlines, or an incorrectly computed result). Please check your code and output before submitting your work to GitHub or Moodle. Ensure your program's output matches the specified output on this page. End the final line of your own program's output with a newline (`\n`). For textbook examples assigned for retyping, preserve the book's printed output unless a course grading note explicitly specifies a difference. Format real numbers using the number of decimal places specified in the sample output.

Ensure your code style is consistent: indent code properly, separate logical blocks with a blank line, and use variable names that follow a consistent naming style and concisely describe the data they store. The code style for all files must conform to the configuration in `.clang-format`. By default, `.clang-format` is set to the WebKit style; see the [WebKit Code Style Guidelines](https://webkit.org/code-style-guidelines) for details. If you prefer a different style, update `.clang-format` accordingly. Ensure that your source files adhere to the selected style. If you receive the error `The file is not formatted consistently with the '.clang-format' configuration.` from the grader, it means your code does not match the style specified in `.clang-format`. Format your source code manually or use VS Code's `Format Document` command (`Shift+Alt+F` on Windows, `Shift+Option+F` on macOS, `Ctrl+Shift+I` on GNU/Linux). However, we recommend starting with manual formatting to build good programming habits.

Use the file and directory names shown in the Expected Repository Structure section, and keep your repository free of unrelated files and code. When a task requires a particular function, base your solution on that function, even if you know a better approach. Your programs must also run without memory errors or undefined behavior; any such error detected by the grader will cause the automated checks to fail.

Graphics tasks are evaluated manually. Check that the grader produces screenshots showing the required graphical content. These artifacts are available from the GitHub Actions run for your instructor to review.

If anything in the requirements is unclear or you need help with a task, contact your practice instructor.

---

## Lab Tasks

Complete the following programming exercises with your lab instructor or on your own.

### Problem #1: Swap Two Numbers

Create a program that swaps two integer values provided by the user. Define a function `void swap(?)` that swaps the values of `a` and `b`. Determine the appropriate parameter list for this function. The function should not return or print any values. It should be called from the `main` function. The `main` function should display the values of `a` and `b` both before and after the swap.

#### Course Grading Notes

Call your function from `main` as `::swap(...)` so the call explicitly names your global function.

#### Sample Input and Output

```
Enter the first value: 2
Enter the second value: 3
Before swapping: a = 2; b = 3;
After swapping: a = 3; b = 2;

```

### Problem #2: Number of Days

Develop a program that calculates the number of days in a specific month for a given year. To structure your code efficiently, implement two functions:

* `int get_days_of_month(const int year, const int month)`: Determines the number of days in the specified month and year. Returns -1 if the month number is incorrect.
* `bool is_leap(const int year)`: Checks whether the given year is a leap year.

#### Sample Input and Output

```
Enter the year: 2000
Enter the month: 2
Number of days: 29

```

```
Enter the year: 1900
Enter the month: 2
Number of days: 28

```

```
Enter the year: 2004
Enter the month: 4
Number of days: 30

```

```
Enter the year: 2004
Enter the month: -5
Incorrect month number.

```

### Problem #3: Greatest Common Divisor (Naive Algorithm)

Develop a program that accepts two arbitrary long integers and outputs their greatest common divisor (GCD). Incorporate the function `long long gcd(long long a, long long b)` within this program to calculate the GCD of `a` and `b`. The solution should be straightforward and avoid using the Euclidean algorithm. Note that slower performance with large numbers is acceptable.

#### Course Grading Notes

Both inputs may be negative, positive, or zero, but are guaranteed to be between -9223372036854775807 and 9223372036854775807, inclusive. The minimum `long long` value (-9223372036854775808) is excluded because its positive magnitude cannot be returned as `long long`. For inputs other than `(0, 0)`, return a nonnegative GCD. For `(0, 0)`, print the message shown below. Call your function from `main` as `::gcd(...)`.

#### Sample Input and Output

```
a: 25
b: 10
GCD(25, 10) = 5

```

```
a: 0
b: 0
GCD(0, 0) is not defined.

```

### Problem #4: Greatest Common Divisor (Euclidean Algorithm)

Develop an updated version of the previous program using the Euclidean algorithm to calculate the greatest common divisor (GCD) of two arbitrary long integers. Ensure the new program is optimized for speed and efficiency, even when processing large numbers within the range of the `long long` data type.

#### Course Grading Notes

Use the same input range and output rules as Problem #3, excluding the minimum `long long` value. Keep the function signature `long long gcd(long long a, long long b)` and call it as `::gcd(...)`.

#### Sample Input and Output

```
a: 2000000000
b: 2000000001
GCD(2000000000, 2000000001) = 1

```

```
a: 0
b: 0
GCD(0, 0) is not defined.

```

### Problem #5: Star

Develop a graphics application that generates an image of a star similar to the one shown in the sample below. To draw the star, you must define and use a function:

```c++
void draw_star(
    int rays,
    const float x, const float y,
    const float inner_radius, const float outer_radius,
    const float rotation_angle,
    const float thickness,
    const Color color)
```

Try to determine the meaning of each parameter by examining the sample image and the parameter names.

The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Star](https://i.imgur.com/JhYjR46.png)

---

## Homework

Read Chapter 6 of Introduction to C++ Programming, 3rd Edition, by Y. Daniel Liang.

Create the following graphics applications using the `raylib` library.

### Homework Problem #6: Stars

Develop a graphics application that generates an image of stars, similar to the one shown in the sample below. To draw the stars, you must define and use a function `draw_star` from Problem #5.

Use randomly generated values (with any seed) for the parameters of the `draw_star` function, which will be called in a loop. The number of stars should be specified by you. You have some artistic freedom, but the image should resemble the one shown in the sample below.

The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Stars](https://i.imgur.com/1v8aBA6.png)

### Homework Problem #7: Spiral

Develop a graphics application that generates an image of a spiral similar to the one shown in the sample below. To draw the spiral, you must define and use a function:

```c++
void draw_spiral(
    const int segments,
    const int cycles,
    const float x, const float y,
    float radius,
    const float rotation_angle,
    const float thickness,
    const Color color)
```

Try to determine the meaning of each parameter by examining the sample image and the parameter names.

The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Spiral](https://i.imgur.com/Ns1q7IM.png)

### Homework Problem #8: Spirals

Develop a graphics application that generates an image of spirals, similar to the one shown in the sample below. To draw the spirals, you must define and use a function `draw_spiral` from Problem #7.

The image should resemble the one shown in the sample below. The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Spirals](https://i.imgur.com/lL54oVf.png)

### Homework Problem #9: Sine Wave

Develop a graphics application that generates an image of a sine wave similar to the one shown in the sample below. To draw the sine wave, you must define and use a function:

```c++
void draw_sine_wave(
    const int segments,
    const int cycles,
    const float start_x, const float start_y,
    const float end_x, const float end_y, const float amplitude,
    const float phase_offset,
    const float thickness,
    const Color color)
```

Try to determine the meaning of each parameter by examining the sample image and the parameter names.

The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Sine Wave](https://i.imgur.com/kU6dmNz.png)

### Homework Problem #10: Sine Waves

Develop a graphics application that generates an image of sine waves, similar to the one shown in the sample below. To draw the sine waves, you must define and use a function `draw_sine_wave` from Problem #9.

The image should resemble the one shown in the sample below. The image should be resolution-independent, meaning it should look good at any window size. However, the window size should be set to 800x450 pixels.

#### Sample

![Sine Waves](https://i.imgur.com/nUyc1fl.png)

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
* `functions`: <https://en.cppreference.com/w/cpp/language/functions>
* `pointers`: <https://en.cppreference.com/w/cpp/language/pointer>
* `references`: <https://en.cppreference.com/w/cpp/language/reference>

### raylib

* Wiki: <https://github.com/raysan5/raylib/wiki>
* Cheatsheet: <https://www.raylib.com/cheatsheet/cheatsheet.html>
* Examples: <https://www.raylib.com/examples.html>
