# Computer Graphics — 27 Important Exam Questions

> **Tip:** Click any arrow (`▸`) below after importing into Notion to expand or collapse the answer while revising!

---

- ▸ **1. Name two types of Flat Panel Display (FPD) technology**
  Flat Panel Displays are thin, lightweight display devices that consume less power than traditional CRT monitors. The two primary types are:
  * **Emissive Displays:** Convert electrical energy directly into light. *Examples:* **Plasma Panels**, **LED** (Light Emitting Diodes), and **OLED** displays.
  * **Non-Emissive Displays:** Use optical effects to convert sunlight or light from an external backlight into graphic patterns. *Examples:* **LCD** (Liquid Crystal Display).
  * 💡 **Memory Trick:** **E**missive = **E**mits its own light; **N**on-emissive = **N**eeds a backlight.

- ▸ **2. Meaning of symmetry in a circle & how it saves calculation time**
  A circle is a highly symmetric figure—dividing it into **8 equal parts (octants)** of $45^\circ$ each makes every octant a mirror image of the others.
  * **How it saves calculation time (8-Way Symmetry):**
    1. Instead of computing pixel coordinates for the entire $360^\circ$ circumference, the algorithm calculates points for **only one octant ($45^\circ$)** (from $x = 0$ to $x = y$).
    2. For every calculated point $(x, y)$, the remaining **7 points** are plotted instantly by swapping coordinates and changing signs: $(x, y)$, $(y, x)$, $(-x, y)$, $(-y, x)$, $(-x, -y)$, $(-y, -x)$, $(x, -y)$, $(y, -x)$.
    3. This reduces mathematical computation time by **87.5%** (doing 1/8th of the work).
  * 💡 **Memory Trick:** Calculate **1 slice** of a pizza, mirror it to get all **8 slices**.

- ▸ **3. What is Composite Transformation?**
  A **Composite Transformation** is the process of combining two or more basic geometric transformations (Translation, Rotation, Scaling) into a **single transformation matrix**.
  * **How it works:** Instead of applying each transformation matrix one by one to every vertex of an object, the individual matrices are multiplied together first to produce one **Composite Matrix ($M$)**.
  * **Formula:** $P' = (M_3 \cdot M_2 \cdot M_1) \cdot P = M \cdot P$
  * **Advantage:** Greatly improves rendering speed and computational efficiency when transforming complex objects with thousands of vertices.

- ▸ **4. What is 3D Computer Graphics?**
  **3D Computer Graphics** is the branch of computer graphics that uses a **three-dimensional representation** of geometric data—defined by three coordinates **$(x, y, z)$** representing width, height, and depth—stored in the computer for performing calculations and rendering 2D images.
  * **Key Stages:**
    1. **3D Modeling:** Creating the mathematical wireframe/mesh of the object.
    2. **Layout & Animation:** Positioning objects and defining movement in 3D space.
    3. **3D Rendering:** Converting the 3D scene into a realistic 2D image using lighting, shading, texture mapping, and projection.

- ▸ **5. Difference between 2D and 3D Object Models**

  | Feature | 2D Object Model | 3D Object Model |
  | :--- | :--- | :--- |
  | **Coordinates** | Uses 2 axes: $(x, y)$ — length and width. | Uses 3 axes: $(x, y, z)$ — length, width, and depth. |
  | **Appearance** | Flat; has no thickness or volume. | Realistic; has depth, volume, and perspective. |
  | **Complexity** | Simple math and low memory usage. | Complex math (projections, hidden surface removal, shading) and high memory usage. |
  | **Examples** | Logos, floor plans, 2D sprites, charts. | Video game characters, CAD parts, animated movies. |

- ▸ **6. What is a Line Clipping Algorithm?**
  **Line Clipping** is the process of identifying which portions of a line lie **inside** a specified rectangular region (called the **Clipping Window** or viewport) and discarding the portions that lie **outside**.
  * **Popular Algorithm — Cohen-Sutherland Line Clipping:**
    * Divides the 2D plane into **9 regions** using a **4-bit Region Code (Outcode)**: **TBRL** (Top, Bottom, Right, Left).
    * **Case 1 (Trivially Accepted):** Both endpoints have code `0000` (entire line is inside).
    * **Case 2 (Trivially Rejected):** Logical `AND` of both endpoint codes $\neq 0000$ (both endpoints share an outside region).
    * **Case 3 (Partially Inside):** Logical `AND` $= 0000$, but codes are not both `0000`. The algorithm calculates the intersection point with the window boundary and clips the outside segment.

- ▸ **7. What is a Frame Buffer?**
  A **Frame Buffer** (also called a **Refresh Buffer**) is a dedicated portion of high-speed video RAM (VRAM) that stores the pixel-by-pixel intensity and color values of the complete image currently being displayed on the screen.
  * Each memory location in the frame buffer corresponds directly to one pixel $(x, y)$ on the monitor.
  * **Color Depth:** On a black-and-white system, 1 bit per pixel is needed (Bitmap). On modern true-color displays, 24 bits per pixel (8 bits each for Red, Green, Blue) are stored (Pixmap).
  * The video controller continuously reads the frame buffer (typically 60 to 120 times per second) to refresh the display screen.

- ▸ **8. Difference between Raster and Vector Graphics**

  | Feature | Raster Graphics | Vector Graphics |
  | :--- | :--- | :--- |
  | **Basic Unit** | Made of a grid of tiny colored dots called **pixels**. | Made of mathematical formulas (points, lines, curves, polygons). |
  | **Scaling / Zooming** | Becomes blurry or pixelated when zoomed in. | Scales infinitely without any loss of quality. |
  | **File Size** | Larger file sizes (depends on resolution). | Smaller file sizes (stores equations, not pixel grids). |
  | **Best Used For** | Digital photographs, realistic paintings. | Logos, typography, CAD drawings, illustrations. |
  | **File Formats** | `.JPG`, `.PNG`, `.BMP`, `.GIF` | `.SVG`, `.AI`, `.EPS`, `.PDF` |

- ▸ **9. How do we generate a circle using the Trigonometric Method?**
  The trigonometric method uses polar coordinates $(r, \theta)$ to plot points along the circumference of a circle centered at $(x_c, y_c)$ with radius $r$.
  * **Equations:** $x = x_c + r \cos\theta$ and $y = y_c + r \sin\theta$
  * **Steps:**
    1. Initialize $\theta = 0^\circ$.
    2. Calculate $(x, y)$ using the formulas above and round to the nearest integer pixel.
    3. Plot the pixel (or all 8 symmetric points if stopping at $\theta = 45^\circ$).
    4. Increment $\theta$ by a small step size $\Delta\theta$ (typically $1/r$ radians) until $\theta = 45^\circ$ (or $360^\circ$).
  * **Drawback:** Calculating $\sin\theta$ and $\cos\theta$ at every step is computationally slow compared to Bresenham's or Midpoint algorithms.

- ▸ **10. Explain 2D Reflection and Shearing Transformations**
  * **2D Reflection:** Produces a **mirror image** of an object relative to a reflection axis (equivalent to a $180^\circ$ rotation in 3D space).
    * *About X-axis:* $(x, y) \rightarrow (x, -y)$
    * *About Y-axis:* $(x, y) \rightarrow (-x, y)$
    * *About Origin:* $(x, y) \rightarrow (-x, -y)$
  * **2D Shearing:** Slants or distorts the shape of an object such that the transformed shape looks as if its internal layers have slid over each other.
    * *X-Direction Shear:* $x' = x + sh_x \cdot y, \quad y' = y$
    * *Y-Direction Shear:* $x' = x, \quad y' = y + sh_y \cdot x$

- ▸ **11. What is Text Clipping and its different types?**
  **Text Clipping** is the technique of removing text characters or strings that fall partially or completely outside the boundaries of a defined clipping window.
  * **Three Types of Text Clipping:**
    1. **All-or-None String Clipping:** The fastest method. If the entire text string's bounding box fits inside the clipping window, the whole string is displayed; if even a tiny part goes outside, the **entire string is discarded**.
    2. **All-or-None Character Clipping:** Checks each individual character's bounding box. Characters completely inside are drawn; any character that crosses the window boundary is completely discarded, while remaining valid characters stay visible.
    3. **Bitmap / Bit-Block (Individual Character) Clipping:** The most accurate but slowest method. Individual pixels (bits) of each character are checked against the window boundary—pixels inside are displayed, and pixels outside are clipped off (cutting a character in half if needed).

- ▸ **12. Explain the core concept of 3D Transformation**
  **3D Transformation** is the mathematical process of changing the position, size, or orientation of an object in three-dimensional space $(x, y, z)$.
  * Every point in 3D space is represented using **4-element Homogeneous Coordinates**: $P = [x, y, z, 1]^T$.
  * All transformations are performed by multiplying the point vector by a **$4 \times 4$ Transformation Matrix**: $P' = T \cdot P$.
  * **Three Core Operations:**
    1. **3D Translation:** Shifts the object along $x$, $y$, and $z$ axes by distances $(t_x, t_y, t_z)$.
    2. **3D Scaling:** Resizes the object along $x$, $y$, and $z$ axes using scaling factors $(s_x, s_y, s_z)$.
    3. **3D Rotation:** Rotates the object by an angle $\theta$ around a specific coordinate axis ($X$-axis, $Y$-axis, or $Z$-axis) using the right-hand rule.

- ▸ **13. Difference between 3D Translation and 3D Rotation**

  | Feature | 3D Translation | 3D Rotation |
  | :--- | :--- | :--- |
  | **Definition** | Moves an object in a straight line from one 3D position to another. | Turns an object around a chosen axis ($X$, $Y$, or $Z$) by an angle $\theta$. |
  | **Orientation** | Orientation and facing direction remain unchanged. | Orientation and facing direction change. |
  | **Equations** | $x' = x + t_x$, $y' = y + t_y$, $z' = z + t_z$ | Uses $\sin\theta$ and $\cos\theta$ on two axes while keeping the rotation axis fixed. |
  | **Math Operation** | Pure vector addition (or matrix multiplication in homogeneous form). | Matrix multiplication involving trigonometric functions. |

- ▸ **14. What is Rotation Transformation?**
  **Rotation Transformation** repositions an object along a circular path in the $xy$-plane around a fixed **pivot point** (usually the origin $(0,0)$) by a specified **rotation angle $\theta$**.
  * **Sign Convention:** Positive $\theta$ = Counter-clockwise (anti-clockwise) rotation; Negative $\theta$ = Clockwise rotation.
  * **2D Rotation Equations (about origin):**
    * $x' = x \cos\theta - y \sin\theta$
    * $y' = x \sin\theta + y \cos\theta$

- ▸ **15. What is Keyframing in Computer Animation and how does a system fill in between?**
  * **Keyframing:** A technique where the animator defines only the **most important frames (Keyframes)** that mark the start and end of a major action or pose change (e.g., Frame 1: hand down; Frame 30: hand raised).
  * **How the system fills the gaps (Tweening / In-betweening):**
    * The computer automatically generates all intermediate frames between two keyframes—a process called **In-betweening (or Tweening)**.
    * It uses **interpolation algorithms** (Linear Interpolation for constant speed, or Spline/Bezier Interpolation for smooth acceleration and deceleration) to calculate intermediate positions, rotations, and sizes for every frame.
  * 💡 **Memory Trick:** **Key**frames = Artist draws start & end; **Tween**ing = Computer fills in-be**tween**.

- ▸ **16. Interactive vs. Passive (Basic) Computer Graphics**

  | Feature | Interactive Computer Graphics | Passive (Non-Interactive) Computer Graphics |
  | :--- | :--- | :--- |
  | **User Control** | User has real-time two-way control over the image using input devices. | User has no control; can only watch the pre-rendered output. |
  | **Communication** | Two-way communication (User $\leftrightarrow$ Computer). | One-way communication (Computer $\rightarrow$ User). |
  | **Input Devices** | Uses mouse, keyboard, touchscreen, joystick, VR controllers. | No real-time input devices needed during playback. |
  | **Examples** | Video games, CAD software, flight simulators, GUI interfaces. | Animated movies, TV commercials, static digital posters. |

- ▸ **17. Basics of a Circle using Cartesian $(x, y)$ and Polar $(r, \theta)$ Coordinates**
  For a circle with center at $(x_c, y_c)$ and radius $r$:
  1. **Cartesian Coordinate System $(x, y)$:**
     * Based on the Pythagorean theorem: $(x - x_c)^2 + (y - y_c)^2 = r^2$
     * Solving for $y$: $y = y_c \pm \sqrt{r^2 - (x - x_c)^2}$
     * *Limitation:* Requires expensive square-root operations and causes uneven pixel spacing near the sides of the circle.
  2. **Polar Coordinate System $(r, \theta)$:**
     * Defines points using radius $r$ and angle $\theta$ (from $0$ to $2\pi$): $x = x_c + r \cos\theta$ and $y = y_c + r \sin\theta$
     * *Advantage:* Produces uniformly spaced points along the circumference.

- ▸ **18. Define Basic 2D Transformations (including Scaling and Rotation)**
  **Basic 2D Transformations** are fundamental geometric operations applied to 2D objects to alter their position, size, or orientation on a 2D plane:
  1. **Translation:** Moves an object from $(x, y)$ to $(x', y')$ by adding translation distances $(t_x, t_y)$: $x' = x + t_x, \quad y' = y + t_y$
  2. **Scaling:** Alters the size of an object by multiplying coordinates by scaling factors $(s_x, s_y)$: $x' = x \cdot s_x, \quad y' = y \cdot s_y$ *(If $> 1$, object enlarges; if $< 1$, object shrinks).*
  3. **Rotation:** Turns an object counter-clockwise around the origin by an angle $\theta$: $x' = x \cos\theta - y \sin\theta, \quad y' = x \sin\theta + y \cos\theta$

- ▸ **19. Difference between Point Clipping and Line Clipping**

  | Feature | Point Clipping | Line Clipping |
  | :--- | :--- | :--- |
  | **Target Primitive** | Checks a single point $P(x, y)$. | Checks a line segment with two endpoints $P_1(x_1, y_1)$ and $P_2(x_2, y_2)$. |
  | **Condition** | Accepted only if $x_{min} \le x \le x_{max}$ and $y_{min} \le y \le y_{max}$. | Can be fully inside, fully outside, or partially inside. |
  | **Intersection Math** | No intersection calculations needed. | Requires calculating boundary intersection points when a line crosses the window. |
  | **Complexity** | Very simple (4 inequality comparisons). | Complex (uses algorithms like Cohen-Sutherland or Liang-Barsky). |

- ▸ **20. What are the 4 Major Areas (Stages) of Animation?**
  Creating a computer animation sequence involves **4 major areas**:
  1. **Storyboard Layout:** Creating a visual outline of the story, sketching key scenes, camera angles, and character movements.
  2. **Object Definitions:** Designing and modeling all characters, props, and background environments using geometric primitives or meshes.
  3. **Key-Frame Specifications:** Defining the exact positions, poses, and properties of objects at major transition points (keyframes) along the timeline.
  4. **Generation of In-Between Frames:** Using software interpolation to automatically generate all intermediate frames between keyframes for smooth motion (typically 24 to 60 frames per second).

- ▸ **21. Explain Zooming, Panning, and 2D Viewing**
  * **2D Viewing:** The pipeline of mapping a selected rectangular portion of a 2D scene in **World Coordinates** (called the **Window**) onto a specified display area on the output device in **Device Coordinates** (called the **Viewport**).
  * **Zooming:** Changing the size of the viewing window while keeping the viewport size fixed.
    * *Zoom In:* Making the Window **smaller** magnifies objects inside the Viewport.
    * *Zoom Out:* Making the Window **larger** shows more of the scene at a smaller scale.
  * **Panning:** Moving the viewing window smoothly across the world-coordinate scene without changing its size—creating the effect of scanning a camera horizontally or vertically across a large picture.

- ▸ **22. Scan-Line Polygon Fill Algorithm**
  The **Scan-Line Polygon Fill Algorithm** fills the interior of a polygon row-by-row (from top scan line to bottom scan line).
  * **How it works:**
    1. For each horizontal scan line $y$, find all **intersection points** between the scan line and the polygon's edges.
    2. **Sort** the intersection $x$-coordinates in ascending order (left to right).
    3. **Pair up** the sorted intersections: $(x_1, x_2), (x_3, x_4), \dots$
    4. **Fill all pixels** lying between each pair of intersections using the **Odd-Even Parity Rule** (crossing an edge toggles filling ON, crossing the next edge toggles filling OFF).

- ▸ **23. How does a system decide which interior pixels need to be colored?**
  Graphics systems use two standard rules to test whether a pixel lies **inside** or **outside** a closed boundary:
  1. **Odd-Even Rule (Parity Rule):**
     * Draw an imaginary straight ray from the pixel $(x, y)$ to infinity in any direction.
     * Count how many polygon edges the ray crosses: **Odd crossings** $\rightarrow$ Pixel is **INSIDE** (color it); **Even crossings** $\rightarrow$ Pixel is **OUTSIDE** (do not color).
  2. **Non-Zero Winding Number Rule:**
     * Assign directions to each polygon edge. Shoot a ray from the pixel to infinity and start a counter at `0`.
     * Add `+1` when crossing an edge going right-to-left (counter-clockwise) and `-1` when crossing an edge going left-to-right (clockwise).
     * If the final sum is **non-zero ($\neq 0$)** $\rightarrow$ Pixel is **INSIDE**; if `0` $\rightarrow$ **OUTSIDE**. *(Better for self-intersecting polygons).*

- ▸ **24. What are Homogeneous Coordinates and why are they essential?**
  **Homogeneous Coordinates** represent a 2D point $(x, y)$ as a **3-element vector** $(x_h, y_h, W)$, where $x = x_h / W$ and $y = y_h / W$ (usually $W = 1$, giving $(x, y, 1)$).
  * **Why they are essential for combining 2D transformations:**
    * In standard 2D coordinates, **Rotation** and **Scaling** use **matrix multiplication**, whereas **Translation** uses **matrix addition** ($P' = P + T$).
    * Because addition and multiplication cannot be merged into one matrix, you cannot easily combine sequences of transformations.
    * By adding the third coordinate ($W = 1$), **Translation also becomes a $3 \times 3$ matrix multiplication**. This allows Translation, Rotation, and Scaling to be multiplied together into **one single $3 \times 3$ Composite Matrix**, drastically speeding up graphics processing.

- ▸ **25. Define Shading and explain Intensity Shading**
  * **Shading:** The process of calculating and applying varying levels of brightness and color across the surface of a 3D object based on light sources, surface orientation, and viewer position to create depth and realism.
  * **Intensity Shading (Interpolated Shading):** Instead of computing complex lighting equations for every single pixel, the system calculates light intensity at polygon vertices and interpolates intensity values across the surface. Two main types:
    1. **Flat (Constant) Shading:** Calculates a single light intensity for the entire polygon face. Fast, but gives objects a faceted, blocky appearance.
    2. **Gouraud Shading (Intensity Interpolation):** Calculates light intensity at each **vertex** of the polygon and linearly interpolates those intensity values smoothly across the interior pixels, eliminating sharp edges between polygons.

- ▸ **26. What is the purpose of a Hidden Surface Removal Algorithm?**
  When rendering a 3D scene onto a 2D screen, objects closer to the camera naturally block objects behind them. **Hidden Surface Removal (Visible Surface Detection)** algorithms identify and eliminate surfaces or parts of surfaces that are obscured from the viewer's line of sight.
  * **Purpose:**
    1. **Visual Realism:** Ensures back faces and occluded objects do not bleed through foreground objects.
    2. **Performance Optimization:** Saves rendering time and memory by skipping expensive shading and texturing calculations on surfaces the viewer cannot see.
    * *Common examples:* **Z-Buffer (Depth Buffer)**, **Back-Face Culling**, and **Painter's Algorithm**.

- ▸ **27. Explain how the Back-Face Culling technique discards invisible surfaces**
  **Back-Face Culling** is a fast, object-space technique that removes polygons facing **away** from the camera before rendering (for example, the back side of a solid cube).
  * **How it works:**
    1. Every polygon has an outward-pointing **Surface Normal Vector ($\vec{N}$)** perpendicular to its face, and a line-of-sight vector $\vec{V}_{sight}$ pointing from the camera to the polygon.
    2. The system computes the **Dot Product** between $\vec{V}_{sight}$ and $\vec{N}$: $\vec{V}_{sight} \cdot \vec{N} > 0$.
    3. **Decision Rule:**
       * If $\vec{V}_{sight} \cdot \vec{N} > 0$ (angle between them is $< 90^\circ$), the surface faces **away** from the viewer $\rightarrow$ **Discard (Cull) it**.
       * If $\vec{V}_{sight} \cdot \vec{N} \le 0$, the surface faces **toward** the viewer $\rightarrow$ **Keep and render it**.
  * **Advantage:** Immediately eliminates roughly **50% of all polygons** in closed 3D objects with a single dot-product check.
- bye bye 
---
done 
python 
