Introduction to Programming, Practice #7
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

Graphics tasks are evaluated manually. Check that the grader produces screenshots and video recordings showing the required graphical content. These artifacts are available from the GitHub Actions run for your instructor to review.

If anything in the requirements is unclear or you need help with a task, contact your practice instructor.

---

## Lab Tasks

Complete the following programming exercises with your lab instructor or on your own.

### Problem #1: Dice

Create a program that simulates the tosses of two six-sided dice, thrown a specified number of times. The program should calculate and display the frequency of each possible sum from the dice rolls. The output table should be properly formatted using the `setw`, `left`, and `right` manipulators. Use widths of 4 and 10 spaces for the first and second columns, respectively.

Use `srand` from `cstdlib` to seed the random number generator with `42` before generating any random numbers. The examples below may use a different seed, so their random results may differ from those of your program. Use the following function to generate random numbers, ensuring consistency with the automated script:

```c++
int rand_from_to(const int from, const int to)
{
    return from + std::rand() % (to - from + 1);
}
```

#### Course Grading Notes

The reference environment for deterministic random output is Ubuntu 26.04 LTS on x86-64, using the GNU C Library (glibc) 2.43. Follow the exact seed, generation formula, and order of calls specified here. The same seed can produce different sequences on macOS, Windows, or a different C library.

#### Sample Input and Output

```
Enter the number of times to throw two dice: 6000
Sum      Count
2          168
3          357
4          452
5          689
6          839
7          981
8          871
9          655
10         490
11         332
12         166

```

### Problem #2: Number of Days

Develop a program that calculates the number of days in a specific month for a given year. To structure your code efficiently, implement two functions: `int get_days_of_month(const int year, const int month)`, which returns the number of days in the specified month and year, and `bool is_leap(const int year)`, which checks whether the given year is a leap year. In the `get_days_of_month` function, use an `int` array called `days` to look up and return the number of days, replacing traditional selection constructs.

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

### Problem #3: Analyze Data

Read a list of five integer numbers. Store these numbers in an array and print the array to the screen. Then, find the minimum and maximum values in the array. Calculate the mean value and the standard deviation of the array values.

The standard deviation can be calculated using the following formula:

$\sigma = \sqrt{\frac{\sum{(x_{i} - \mu)^2}}{N}}$

In this formula, $N$ is the array size, $\mu$ represents the mean value of the array, and $x_i$ represents each individual number in the array.

You must create an `int` array called `numbers` and use it even if it is possible to solve the problem without it.

#### Sample Input and Output

```
Enter the element at index 0: 1
Enter the element at index 1: 2
Enter the element at index 2: 3
Enter the element at index 3: 4
Enter the element at index 4: 5
Data:
1 2 3 4 5
Min: 1
Max: 5
Mean: 3.00
SD: 1.41

```

### Problem #4: Reverse

Read a list of five numbers and store them in an array. Print the array to the screen. Next, reverse the order of the elements in the array in memory. Perform the reversal in place without creating a new array. Print the modified array to the screen again. Use an `int` array called `data` for this task. Create functions such as `void print_data(...)` and `void reverse_data(...)` to structure your code efficiently. Determine the appropriate parameters and their types for these functions.

#### Sample Input and Output

```
Enter the element at index 0: 3
Enter the element at index 1: 1
Enter the element at index 2: 5
Enter the element at index 3: 6
Enter the element at index 4: 0
Before reversing:
3 1 5 6 0
After reversing:
0 6 5 1 3

```

### Problem #5: Circles

Develop a graphics application that generates an animation of two circles moving from side to side across the screen, leaving a trail behind as demonstrated in the sample below.

Create your own data type named `circle` using a plain C struct, like this:

```c++
struct circle {
    float x;
    float y;
    float dx;
    float dy;
    float radius;
    Color color;
};
```

Create and use variables of type `circle` to represent the circles in your program. Refer to the class directions on how to work with plain C structs in C++.

Note that the window size should be set to 450x450 pixels. You may use arrays for this task, but it is not mandatory.

#### Sample

You can click on the picture to watch the video.

[![Circles](https://i.imgur.com/fSOmTIC.png)](https://drive.google.com/file/d/1u5YN1zqQDG8Nx2mmIG-_rQkWLL7wB94I/view?usp=share_link)

---

## Homework

Read Chapters 7 and 8 of Introduction to C++ Programming, 3rd Edition, by Y. Daniel Liang.

Create the following graphics applications using the `raylib` library.

### Homework Problem #6: Ping-Pong

Develop a graphics application that generates an animation of two circles moving side to side at a 45-degree angle across the screen. The circles should leave a trail behind them, as demonstrated in the sample below.

Create your own data type named `circle` using a plain C struct, like this:

```c++
struct circle {
    float x;
    float y;
    float dx;
    float dy;
    float radius;
    Color color;
};
```

Create and use variables of type `circle` to represent the circles in your program.

Note that the window size should be set to 800x450 pixels. You may use arrays for this task, but it is not mandatory.

#### Sample

You can click on the picture to watch the video.

[![Ping](https://i.imgur.com/N3evDwY.png)](https://drive.google.com/file/d/1O2afvCYdF20ChfssGhL8CKrIfb9cRvYU/view?usp=share_link)

### Homework Problem #7: Lines

Develop a graphics application that generates an animation of two small circles moving side to side at a 45-degree angle across the screen connected with a red line. The circles and the line should leave a trail behind them, as demonstrated in the sample below.

Use plain C structs to create composite data types if you find them necessary to improve the quality of your code.

Note that the window size should be set to 800x450 pixels. You may use arrays for this task, but it is not mandatory.

#### Sample

You can click on the picture to watch the video.

[![Lines](https://i.imgur.com/Cpl6mBP.png)](https://drive.google.com/file/d/1fXWOf_w_sCwTOHT6RyJsk2OsGcmD-HDQ/view?usp=share_link)

### Homework Problem #8: Spark

Develop a graphics application that generates an animation of two small circles with outlines moving side to side at a 45-degree angle across the screen. The circles should be connected by lines simulating a spark of electricity. Both the circles and the lines should leave a small trail behind them, as demonstrated in the sample below.

Use plain C structs to create composite data types if you find them necessary to improve the quality of your code.

Note that the window size should be set to 800x450 pixels. You may use arrays for this task, but it is not mandatory.

#### Sample

You can click on the picture to watch the video.

[![Spark](https://i.imgur.com/yvqryzy.png)](https://drive.google.com/file/d/1lF1xsWnXCxSaGAoHofyDcGr0YKAZGJky/view?usp=share_link)

### Homework Problem #9: Motion

Develop a graphics application that generates an animation of numerous small circles moving side to side at various angles across the screen. Use random values (with any seed) to determine positions, movement speed, and other parameters. The circles should leave a trail behind them, as shown in the sample below.

Use plain C structs to create composite data types if you find them necessary to improve the quality of your code.

Note that the window size should be set to 800x450 pixels. You must use arrays to store the circles' data.

#### Sample

You can click on the picture to watch the video.

[![Motion](https://i.imgur.com/ZeK6TcP.png)](https://drive.google.com/file/d/1MGJqy6Pat51okNIlyaqoMyrLDUdXB_gg/view?usp=share_link)

### Homework Problem #10: Stars

Develop a graphics application that generates an animation featuring many stars bouncing around from one side of the screen to the other. Use random values (with any seed) for positions, sizes, colors, speed of movement, and other parameters. Each star should rotate around its center, either clockwise or counterclockwise. You have some artistic freedom, but the animation should resemble the one shown in the sample below. You can reuse the star code from the previous lab.

Use plain C structs to create composite data types if you find them necessary to improve the quality of your code.

Note that the window size should be set to 800x450 pixels. You must use arrays to store the stars' data.

#### Sample

You can click on the picture to watch the video.

[![Stars](https://i.imgur.com/3UTlwb1.png)](https://drive.google.com/file/d/1Gmhfrioig31BlrunWqSXgM0n3nIWixj-/view?usp=sharing)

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
* `arrays`: <https://en.cppreference.com/w/cpp/language/array>
* `struct`: <https://en.cppreference.com/w/cpp/language/class>

### raylib

* Wiki: <https://github.com/raysan5/raylib/wiki>
* Cheatsheet: <https://www.raylib.com/cheatsheet/cheatsheet.html>
* Examples: <https://www.raylib.com/examples.html>
