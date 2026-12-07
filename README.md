# Assignment 4: Parametric Structural Canopy

![Example Canopy](images/canopy.jpg)

---

## Objective

Build one parametric structural canopy with a heightmap-driven roof, surface panels and recursive 3D supports. Choose the rules that suit your design. Use at least three Grasshopper Python 3 components and choose where they exchange geometry. Implement one or more canopy components with OOP.

## Component outlines

| Grasshopper component | Possible starting material | Matching Python file |
| --- | --- | --- |
| Generate Surface | Your A3 height field and roof surface | [Surface generation](surface_generation.py) |
| Generate Supports | Your A2 recursive growth and spatial influences, extended into 3D | [Branching supports](branching_supports.py) |
| Generate Panels | Your A3 panel layout and fit measurements | [Adaptive panelization](adaptive_panelization.py) |

Open the [Grasshopper starter](parametric_canopy.gh) in Rhino 8 or adapt an earlier definition. Each starter component contains the same TODOs as its Python file. Read the outlines alongside your code for each component's purpose, suggested inputs and expected outputs. You may change the wiring and add ports or components to suit your project.

For direct roof contacts, the panel and support components can both read the same surface. For contacts at seams or shared vertices, connect the panel component's optional `attachment_targets` output to the supports. For a support-led panel layout, pass `contact_points` from supports to panels. Choose one direction for the connection between these two components.

Follow the [assignment brief](BRIEF.md) and use the [report template](TEMPLATE.md) to prepare your final `README.md`. Submit your `.gh` with one matching `.py` file for every Python 3 component, including any you add. Include any shared modules you use and save your comparison views in `images/`.
