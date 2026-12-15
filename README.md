<img src=".github/banner.svg" width="100%" alt="Algorithm Visualizer in C++ with raylib"/>

<p align="center">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/raylib-graphics-black?style=flat-square"/>
  <img src="https://img.shields.io/badge/built-one_day_at_a_time-818cf8?style=flat-square"/>
</p>

> **Data structures are way easier to understand when they move.** 📊
> A visualizer for sorting algorithms and data structures, built from scratch in C++ with raylib, one day at a time, alongside a blog series.

## 🎬 What you can watch

| Algorithms | Data structures |
|---|---|
| 🫧 Bubble sort | 🔗 Linked list (insert / delete, with `HEAD` and `NULL` drawn out) |
| 🔀 Merge sort | 🌳 Binary tree (add / delete nodes) |
| ⚡ Quick sort | 📚 Stack (push / pop, plus an alternate approach) |

It also has a main menu to switch between **Algorithm** and **Data Structure** modes, and a few animation experiments like bouncing balls that taught me raylib's game loop.

## 📅 The build log

The repo is organised the way it was built, so you can follow along from the first window to a working app:

| Day | Milestone |
|---|---|
| 1–2 | Window, globals and the main menu |
| 3 | First sorting pass |
| 4 | Bubble, merge and quick sort drawn as bars and lines |
| 5 | Animation basics |
| 6 – 6.5 | Linked-list visualizer |
| 7 | Binary tree |
| 8 | Stack |
| 9 | Binary tree visuals |
| 11 | Refinements to the stack |

## 🚀 Build

Install [raylib](https://www.raylib.com/) first (`brew install raylib`, `vcpkg install raylib`, or the Windows installer). Then, for example:

```bash
cd "Day 4"
g++ quick.cpp -o quick -lraylib            # macOS/Linux (+ -framework flags on macOS if needed)
./quick
```

## 💡 What I learned

- The **raylib** render loop: input, update, then draw, every frame
- Turning algorithm *state* into something you can *see*
- That drawing a linked list makes you understand pointers far better than any diagram

---

<p align="center"><sub>Made with ☕ by <a href="https://github.com/moezmustafa">Moeez Mustafa</a></sub></p>
