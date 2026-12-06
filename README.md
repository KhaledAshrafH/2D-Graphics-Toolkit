<div align="center">

<img src="assets/2D-Graphics-Toolkit-cover-rounded.png" alt="2D Graphics Toolkit cover" width="100%" />

# 2D Graphics Toolkit

**A Win32 paint program in C++ where every pixel is placed by hand: 27 classic line, circle, ellipse, curve, filling and clipping algorithms, picked from the menu bar and drawn with the mouse.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Win32_API-0078D4?style=for-the-badge" alt="Win32 API" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/2d-graphic-toolkit"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/2D-Graphics-Toolkit/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**2D Graphics Toolkit** is a Windows paint program built for the *Computer Graphics* course at FCAI, Cairo University. It does **not** call any GDI shape function such as `LineTo` or `Ellipse`. Each of its **27 drawing tools** is a textbook rasterisation algorithm that plots the shape one pixel at a time with `SetPixel`. You pick a tool and a colour from the menu bar and click points on the canvas. Every shape is recorded, so the whole drawing can be stored in a file and drawn again later.

<table>
  <tr>
    <td align="center"><b>27</b><br /><sub>drawing tools</sub></td>
    <td align="center"><b>10</b><br /><sub>menus</sub></td>
    <td align="center"><b>10</b><br /><sub>colours</sub></td>
    <td align="center"><b>4</b><br /><sub>cursors</sub></td>
    <td align="center"><b>1</b><br /><sub>C++ file, ~2,250 lines</sub></td>
  </tr>
</table>

## 🎨 Gallery

The images below were drawn by the project's own algorithms. For this README, the drawing functions from `main.cpp` were compiled **unchanged** against a small stand-in for `SetPixel` / `GetPixel` that writes to an image (the Win32 window itself could not be run on the Linux build machine).

**Drawing:** lines, circles, ellipses and a cardinal spline

<p align="center"><img src="assets/drawing.png" alt="DDA, midpoint and parametric lines; five circle algorithms; three ellipse algorithms; cardinal spline through six points" width="100%" /></p>

**Filling:** circle quarters, curve-filled square and rectangle, polygon fills and flood fill

<p align="center"><img src="assets/filling.png" alt="Quarter fills with lines and circles, Hermite-filled square, Bezier-filled rectangle, convex and non-convex polygon fill, recursive and non-recursive flood fill" width="100%" /></p>

**Clipping:** rectangle, square and circle windows

<p align="center"><img src="assets/clipping.png" alt="Cohen-Sutherland line clipping, point clipping, Sutherland-Hodgman polygon clipping, and point and line clipping against a circle" width="100%" /></p>

<sub>The light-grey lines show the input before clipping. They are drawn only for these pictures; the app draws only the part that is kept.</sub>

## ✨ Algorithms

| Menu | Tool | How it works in `main.cpp` |
|---|---|---|
| **Line** | DDA | Steps one pixel along the major axis and adds a floating-point increment to the other |
| | Midpoint | Integer decision variable (Bresenham style), all eight octants |
| | Parametric | `P = P1 + t (P2 − P1)` for `t` from 0 to 1 in steps of 0.001 |
| **Circle** | Direct | `y = √(R² − x²)`, mirrored with 8-way symmetry |
| | Polar | `x = R cos θ`, `y = R sin θ`, with `Δθ = 1/R` |
| | Iterative Polar | Rotates the previous point by `Δθ`; `cos Δθ` and `sin Δθ` are computed once |
| | Midpoint | Decision variable updated by `2x + 3` or `2(x − y) + 5` |
| | Modified Midpoint | Same, with second-order differences `d1`, `d2` (additions only) |
| **Ellipse** | Direct | Solves the ellipse equation in two regions, split where the slope is 1 |
| | Polar | Incremental rotation, scaled by `a/b` |
| | Midpoint | Two-region midpoint decision variables |
| **Filling** | Circle → with lines | Radial lines from the centre to each point of the chosen quarter |
| | Circle → with other circles | Concentric midpoint-circle arcs inside the chosen quarter |
| | Square | Vertical **Hermite** curves, `side / 128` apart |
| | Rectangle | Horizontal **Bézier** curves, `width / 128` apart |
| | Convex | Edge table with `xmin` / `xmax` per scan line |
| | Non Convex | Edge table + **active edge list** sorted by `x`, filled between pairs |
| **FloodFill** | Recursive | 4-connected recursion |
| | Non Recursive | Same fill with an explicit `std::stack` |
| **Clipping algorithms** | Rectangle → Point, Line, Polygon | Point test · **Cohen–Sutherland** outcodes · **Sutherland–Hodgman** against the 4 edges |
| | Square → Point, Line | Point test · Cohen–Sutherland |
| | Circle → Point, Line | Distance to the centre ≤ R · DDA that keeps only pixels inside the circle |
| **Curve** | Cardinal Spline | Tangents `Tᵢ = (Pᵢ₊₁ − Pᵢ₋₁) / 2`; each segment is a Hermite curve |

The other menus are **Mouse_cursor** (arrow, cross, hand, help), **Colors** (red, blue, white, green, black, yellow, cyan, magenta, teal, purple) and **Settings** (Store, Load, Clear).

## 🔄 How It Works

```mermaid
flowchart LR
    M[Menu bar] -->|WM_COMMAND| T[current tool<br/>and colour]
    C[Console] -->|number of points| T
    K[Keys 1–4] -->|WM_CHAR| Q[circle quarter]
    L[Left click] -->|WM_LBUTTONDOWN| P1[first point]
    R[Right click] -->|WM_RBUTTONDOWN| D{tool}
    T --> D
    Q --> D
    P1 --> D
    D --> A[algorithm] --> S[SetPixel on the<br/>window's DC]
    D --> REC[(shape record<br/>in memory)]
    REC -->|Settings → Store| F[(database.txt)]
    F -->|Settings → Load| A
```

The **right click** draws. Lines and circles take a left click first; most other tools only use right clicks:

| Tool | Clicks |
|---|---|
| Line | **Left**: start · **Right**: end |
| Circle | **Left**: centre · **Right**: a point on the circle |
| Circle quarter fill | Press **1–4** for the quarter (1 = top right, 2 = top left, 3 = bottom left, 4 or any other key = bottom right), then **Left**: centre · **Right**: radius |
| Ellipse | **Right** ×3: end of the first axis, end of the second axis, centre |
| Convex / Non Convex | Type the number of points in the console, then **Right**-click the vertices |
| Flood fill | **Right**-click inside a shape whose border is in the current colour; the fill is green |
| Rectangle / Square window | **Right**: top-left corner, then one click per side length; then right-click the points or line ends to clip |
| Circle window | **Right**: centre, then a point on the circle; then right-click the points or line ends to clip |
| Cardinal Spline | Type the number of points in the console, then **Right**-click the control points |

Every finished shape adds a line to the record, for example `DDA,120,80,400,300,255`: the tool, its points and the colour as a `COLORREF` number. **Store** writes the record to `database.txt` in the working folder, **Load** reads it back and redraws each shape, and **Clear** wipes both the canvas and the record.

> [!WARNING]
> **Known issues (found by reading the code and running the drawing functions):**
> - **The canvas is not repainted.** There is no `WM_PAINT` handler, so resizing or minimising the window erases the drawing. Use *Store* and *Load* to bring it back.
> - Every window message calls `GetDC` and `CreateSolidBrush` and never releases them, so the program leaks GDI handles while it runs.
> - **Square** fill takes its side length from the clicked point's `|x − y|`, and **Rectangle** fill reads `p[2]` from a 2-element array, so their sizes do not follow the mouse.
> - **Convex** fill needs *n + 1* clicks for *n* points. Both polygon fills keep at most 10 vertices.
> - **Polygon** clipping does not ask for the number of vertices; it uses the last number typed in the console (6 at start).
> - In **Rectangle → Line** clipping, the first line starts at the click that set the window's width.
> - The circle tools always draw a **black** outline and the quarter fills are always **red**, whatever colour is chosen. **Magenta** sets the same colour as **Cyan**.
> - The non-recursive flood fill is stored as `FloodFill_Recursive`, so *Load* replays it with the recursive version.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++14 (one file, about 2,250 lines) |
| **Graphics** | Win32 GDI: only `SetPixel` and `GetPixel`, no built-in shape functions |
| **UI** | Win32 window, menu bar and cursors, Console window for numeric input |
| **Build** | CMake 3.22, MinGW-w64 g++ |
| **Persistence** | `database.txt`, one CSV line per shape |

## 📁 Project Structure

```text
2D-Graphics-Toolkit
├── main.cpp          # the whole program: algorithms, save/load, window procedure, menus, WinMain
├── CMakeLists.txt    # target GraphicPackage, C++14
└── .idea/            # CLion project settings
```

## 🚀 Getting Started

**Prerequisites:** Windows with **MinGW-w64** (for example the one bundled with CLion) and CMake 3.22+. Visual C++ is not supported: `AddMenus` uses variable-length arrays, a GCC extension that MSVC does not support.

```bash
git clone https://github.com/KhaledAshrafH/2D-Graphics-Toolkit.git
cd 2D-Graphics-Toolkit
cmake -B build -G "MinGW Makefiles"
cmake --build build
build\GraphicPackage.exe
```

Or compile in one line (`-lgdi32` is needed for `SetPixel` and `GetPixel`):

```bash
g++ -std=c++14 main.cpp -o GraphicPackage.exe -lgdi32
```

The program is a console application, so a console window opens next to the 800 × 600 canvas. Keep it visible: the polygon and spline tools ask for the number of points there.

> [!NOTE]
> The code includes `<Windows.h>` with a capital W. That works on Windows. To cross-compile on Linux with `x86_64-w64-mingw32-g++`, change it to `<windows.h>`. This README's build check used that compiler (GCC 13): it builds with warnings only.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Noura Ashraf | [@NouraAshraff](https://github.com/NouraAshraff) |
| Samaa Khalifa | [@SamaaKhalifa](https://github.com/SamaaKhalifa) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Ahmed Ibrahim | [@Ahmed-Ibrahim-30](https://github.com/Ahmed-Ibrahim-30) |

## 🙏 Acknowledgments

Built for the *Computer Graphics* course at the Faculty of Computers and Artificial Intelligence, Cairo University. Thanks to Prof. Reda A. El-Khoribi for the guidance throughout the course.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
