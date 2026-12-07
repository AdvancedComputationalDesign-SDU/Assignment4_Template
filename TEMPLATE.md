# Assignment 4: Parametric Structural Canopy Documentation

## Table of Contents

- [Pseudo-Code](#pseudo-code)
- [Technical Explanation](#technical-explanation)
- [Design Variations](#design-variations)
- [Challenges and Solutions](#challenges-and-solutions)
  - [Development Record](#development-record)
- [References and AI Acknowledgments](#references-and-ai-acknowledgments)
  - [AI Assistance Record](#ai-assistance-record)

---

## Pseudo-Code

*(Provide detailed pseudo-code explaining the logic of your program. Outline your components for heightmap generation, recursive geometry and tessellation, and how they contribute to the final structural canopy.)*

Begin with a short overview of the Grasshopper definition. Which components exchange geometry, and how do your connections serve the design? Sketch the wires or annotate a screenshot if helpful.

For each component, name its matching `.py` file and record its **description**, **inputs**, **outputs** and **assumptions**, then write your own **pseudo-code**. Add a block for any other component you used.

#### Generate Surface

*[Your heightmap and surface-generation pseudo-code]*

#### Generate Supports

*[Your branching and attachment pseudo-code]*

#### Generate Panels

*[Your tessellation pseudo-code]*

Mark where your chosen class is used in the relevant block.

---

## Technical Explanation

*(Provide a concise explanation of your code. Discuss how your approach generates the final structural canopy and the mathematical principles involved.)*

1. **Heightmap Generation**
   - Describe how you compute a 2D height field using NumPy. Which parameters control its shape?
2. **Point Grid Creation**
   - Explain how your samples are laid out across the canopy footprint.
3. **Point Grid Manipulation**
   - How do the field values become elevations in model units? Give the expected and observed Z coordinate for one sample.
4. **Surface Construction**
   - Describe how you construct the NURBS reference surface from the modified points.
5. **Tessellation**
   - Explain how the surface is tessellated. What determines the layout, and which outputs are used elsewhere in your definition?
6. **Support Structure Generation**
   - Outline your recursive branching method. Describe where the supports begin, how branches grow and stop, and how you check contact with the intended geometry.

In the topic where you used OOP, trace **one instance**. What geometric state did it hold, what did its method decide, and where can that decision be seen in the canopy?

---

## Design Variations

*(Include images and descriptions for one controlled comparison. Explain the difference between the two runs, or why two implementations of the same rule agree.)*

### Parameter Tables

*(Provide the exact parameter sets and seeds used for each run. Add or remove columns to reflect your implementation.)*

| Design | Height scale | Grid divisions | Branch length | Branch angle | Depth | Seed | Parameter or rule being compared |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | | | | | | | |
| B | | | | | | | |

1. **Variation A — reference**
   - Insert your reference view. Name the settings and describe the result.
2. **Variation B — comparison**
   - Insert the comparison view. State what changed, what you held fixed and what you observed.

Identify your complete canopy and include a close-up of a terminal branch. Name its target, measured endpoint gap and tolerance in model units. The same figures can also show your object example.

---

## Challenges and Solutions

*(Discuss any challenges you faced during the assignment and how you overcame them.)*

### Examples

Excessive panel distortion, an unexpected height, or a branch attachment that misses the canopy are possible topics. Choose a challenge you actually encountered. What did you observe, what did you change, and how did you check the result?

### Development Record

Every student completes this compact record; reuse your comparison and integration evidence.

- **Intention and prediction:** What did you expect from your integration and chosen parameter change?
- **Meaningful revision:** Show a before/after rule, excerpt, diff, or commit and explain the decision and effect.
- **Checks:** What did you expect, and what did you observe? You can refer to the height sample, terminal contact and class decision already shown in your report.
- **Study conclusion:** What did the controlled comparison reveal, and which settings did you select?
- **Learning and limitations:** What do you understand better about OOP, your chosen class, recursion, mapping and integration? What remains uncertain?

---

## References and AI Acknowledgments

*(List any resources you used or found helpful during the assignment.)*

Group your sources as appropriate for your work, for example Python for CAD applications, Grasshopper, mathematical functions and recursion, or surface tessellation techniques.

### AI Assistance Record

Follow the [AI policy](BRIEF.md#academic-integrity-and-ai-tool-use). If you used no AI, write **“I did not use AI tools for this assignment.”** and omit the tool/interaction prompts below. Retain the Development Record.

An attachment check, controlled comparison or chosen-agent state trace can support both records.

#### Tools and Scope

Name each interface, model/version where known, approximate date, mode (chat, autocomplete, or agent), purpose, and affected parts of the submission. Unknown details can be stated as unknown.

#### Selected Interactions

Select **two or three consequential interactions where available**, or fewer if fewer occurred. For each:

1. **Request and response:** Include the actual prompt or agent instructions and a relevant response/code excerpt. For routine autocomplete without a prompt, identify a representative accepted change.
2. **Contribution:** Identify the affected file/block and a before/after excerpt, diff, or commit. If assistance was conceptual only, state that. Credit an AI-supplied initial approach.
3. **Decision:** Explain what you accepted, adapted, or rejected and why. An AI error or rejection is not required.
4. **Check and learning:** State your expectation, the result you personally inspected, your conclusion, and what you learned or still question. Distinguish agent-created tests or executed commands from your own interpretation. Refer to existing development evidence where relevant.

For coding agents, identify affected files or relevant changes and what you retained. A full transcript is not routinely required. Remove credentials and private personal information from excerpts.

---

*(Feel free to expand upon these sections to fully capture your work and learning process.)*
