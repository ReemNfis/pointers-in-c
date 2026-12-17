# Pointers in C: From &x to argv

An interactive quiz page for the session I presented to my Holberton cohort on December 8, 2026. After each part of the slides, we opened this page on the screen and answered the questions together.

Live page: https://reemnfis.github.io/pointers-in-c/

## The idea

Pointers are hard because you can't see them. Most explanations jump straight to `*`, `&` and addresses, and the picture never forms. So I built the whole session around one real-life story and kept every question inside it:

| In the story | In C | In code |
|---|---|---|
| A house | Variable | `int cakes = 5;` |
| The house number | Address | `&cakes` |
| What is inside the house | Value | `5` |
| A note with the house number written on it | Pointer | `int *p = &cakes;` |
| A note that points to another note | Pointer to pointer | `int **pp` |

Once the picture is clear, the syntax is just a way of writing it down.

## Why a quiz page

- Reading code is not the same as predicting what it does. Each question asks you to commit to an answer before you see it.
- Pointer bugs are silent until they crash. Several questions show code that compiles and ask whether it runs or crashes, and why.
- The page follows the same order as the slides, so it works as a short review after each part, not a test at the end.

## Concepts covered

| # | Part | Key ideas |
|---|---|---|
| · | Basics | Operators, `if`, `for` |
| 1 | Memory and address | Memory, address, value, `&` |
| 2 | The pointer | `int *p`, dereference |
| 3 | Pointers and functions | Pass by value, pass by reference |
| 4 | Pointer mistakes | Wild pointer, `NULL`, dangling pointer, segmentation fault |
| 5 | Arrays and pointer arithmetic | Arrays, `p + 1` |
| 6 | Strings | `char *`, the `'\0'` terminator |
| 7 | Pointer to pointer | `int **` |
| 8 | Array of pointers and 2D arrays | `int *arr[]`, `int m[r][c]` |
| 9 | Dynamic memory | Stack, heap, `malloc`, `free` |
| 10 | Structures | `struct`, `typedef`, `.` and `->` |
| 11 | Function pointers | Callbacks, dispatch tables |
| 12 | Reading declarations | The right-left rule |
| 13 | Command-line arguments | `argc`, `argv` |

## The approach

The page has 42 questions in 14 parts, using 10 question types so the same idea is seen from different angles:

| Type | What you do |
|---|---|
| What does it print? | Predict the output of a short program |
| Complete the code | Fill in the missing part, then reveal it |
| Find the bug | Pick the line that breaks the program, then see the fix |
| Runs or crashes? | Decide for each line whether it runs or crashes |
| Order the lines | Put shuffled lines in the right order |
| Memory before and after | Watch the houses change value after the code runs |
| Pick the fix | Choose the correct version of a broken function |
| Translate the declaration | Read a declaration like `int (*f)(int)` in plain words |
| How many trips? | Count how many jumps a pointer makes to reach a value |
| Pick the definition | Match a term to its meaning |

Each question has a hidden answer with a short explanation, and an optional 30-second timer for live sessions.

## How to use

Open the live page, or download `index.html` and open it in any browser. No installation or internet connection is needed beyond the fonts.

| Key | Action |
|---|---|
| Space | Reveal the answer |
| ← / → | Next / previous question |
| N | Next part |
| T | Start the 30-second timer |
| F | Full screen |

## Files

| File | Purpose |
|---|---|
| `index.html` | The full quiz page: questions, layout and logic in one self-contained file |
| `README.md` | This document |

## Author

Reem Alnafisah · [LinkedIn](https://www.linkedin.com/in/reemnifs) · [GitHub](https://github.com/ReemNfis)
