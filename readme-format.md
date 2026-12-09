# README Format

Standard for `README.md` files in ROS 2 repositories (single- and multi-package) and hardware projects (robots, embedded and microcontroller code, vehicles). The README is a concise overview of the project, its hardware and software architecture, and the steps required to set up, install, build, run, and integrate it. Detailed technical documentation belongs in `docs/`.

[`example_readme.md`](example_readme.md) shows every section and element this format allows, filled in for a fictional robot.

Prefer concise prose, diagrams, equations, code blocks and compact lists to tables in all project documentation. Reserve tables for genuine row-and-column comparisons or dense structured reference data when they materially improve readability. Do not add tables by default; preserve existing tables when useful.

## General Conventions

- Use Markdown and GitHub Flavored Markdown; use HTML only when needed for the centered header and images.
- Use one top-level heading, consistent section names, and the section order defined below.
- Keep descriptions to one line wherever possible. Prefer bullets and code blocks for descriptions and procedures.
- Use tables for dense reference data read across columns: hardware components, pinouts, script and launch arguments (`Argument`, `Default`, `Description`), modes, test results and demonstration videos. Never convert such a table to bullets.
- Use backticks for package, node, topic, parameter, executable, file, and directory names.
- Use relative links for repository files and direct links to external dependencies and references.
- Document actual interfaces, supported environments, and requirements; do not infer unverified functionality from filenames or advertise untested compatibility.
- Omit inapplicable sections and unused placeholders. For an existing node with no publishers or subscribers, write `None` under the corresponding label.
- Do not include AI credits, AI commentary, development-session summaries, or extraneous metadata. Preserve all required human and third-party attribution.
- Keep the README synchronized with the source code, `package.xml`, build configuration, launch files, and configuration files.

## Updating an Existing README

When bringing an existing README into this format, add to it; do not rewrite it.

- Keep the original text and wording verbatim, including curated overviews, architecture descriptions, control-loop pseudocode, setup guides, tables and media. Do not simplify, shorten, paraphrase or reorder sentences.
- Add only what is missing: the centered header and badges, **Key Dependencies**, the Overview, a table of contents, and any missing sections from [Section Order](#section-order).
- Move whole sections, unchanged, into the standard order, and rename a heading only to the standard name for the same content (for example "Project Overview" to "Description"). A section may be split only along its existing subsections (for example hardware steps of a setup guide into Hardware Setup); never reword its text.
- Formatting fixes that keep the wording are allowed, for example putting pseudocode or commands in fenced code blocks so they render.
- Fix only clear errors (broken links, typos) and list each fix in the commit message.
- Before the first substantial change, save the previous version as `README_OLD.md` next to `README.md`.
- Put maintenance notes (`README_OLD.md` pointers, reformat remarks, missing-file observations and other AI-generated review notes) in a `NOTES.md` next to `README.md`, not in the README.

## Section Order

1. **Header:** title, badges, **Key Dependencies**, **Documentation**.
2. **Overview:** one or two sentences, directly below the header.
3. **Table of Contents**
4. **Description:** the full project description (see below); the Overview is its short form.
5. **Hardware Architecture** (hardware projects)
6. **Wiring:** circuit diagram, then the Pinout Summary (hardware projects).
7. **Hardware Setup:** preparing the board, wiring, calibration (hardware projects).
8. **Software Architecture:** summary, Key Modules, Packages and Nodes (ROS 2), Data Flow, Control Loop, File Structure.
9. **Dependencies**
10. **Quick Start** (optional)
11. **Installation**
12. **Build**
13. **Usage:** per script or launch file, with argument tables.
14. **Configuration** and **Launch Files**
15. **Tests** (optional)
16. **Demonstration Videos** (optional)
17. **Implementation Status** (optional)
18. **Authors and Contributors** (with Acknowledgements)
19. **References**
20. **License**
21. **Related Repositories** (optional)

Hardware always comes before software: what the hardware is, how it is wired, and how it is set up, before the software that runs on it. Projects without hardware omit sections 5–7.

## Section Requirements

### Header

Inspired by [Pinocchio](https://github.com/stack-of-tasks/pinocchio/blob/devel/README.md) and [Coal](https://github.com/coal-library/coal/blob/devel/README.md).

1. Center the project name and optionally a project logo.
2. Place a centered row of compact, hyperlinked badges immediately below the title. Use Shields.io for static badges and the actual CI provider for dynamic build/test badges.
3. List hyperlinked key dependencies (**Key Dependencies:**), and link to `docs/`, the project page and any external technical document (**Documentation:**).

Use only relevant, accurate badges: ROS distribution, operating system, language standard, CI status, documentation, license, and release version. Do not invent successful builds or tests. Link each badge to its corresponding resource. Avoid download counters, decorative badges, and AI-service badges. An optional logo should be stored in the repository and have descriptive alternative text.

### Overview and Description

The **Overview** is one or two sentences directly below the header: what the project is and what it does.

The **Description** follows the table of contents and is the full account: what was built, for which competition, course, client or sponsor, the main hardware, and what orchestrates the system. Link the project page (media, results) and any technical document. Credit upstream implementations the project builds on, and state honestly what is implemented, preferred and tested.

A high-level **data-flow diagram** may follow the Description: an SVG from `docs/diagrams/`, or a Mermaid `flowchart` when no SVG exists (see [Data Flow](#data-flow)).

### Hardware Architecture

A table of subsystems or components with **Description** and **Interface** columns (GPIO, PWM, I²C, SPI, UART, CSI, USB).

### Wiring

1. **Circuit Diagram:** an image of the circuit or wiring diagram stored in the repository, with descriptive alternative text, and a note on any connection the image does not show.
2. **Pinout Summary:** one table per board, with peripheral, pin(s) and notes. State the numbering scheme in the column header (for example BCM), use `→` to map each signal to its pin (`IN1 → 14 · IN2 → 15 · PWM/EN → 18`), mark optional or disabled-by-default devices, and name the code variable or argument that sets each pin. Follow it with one sentence on how to remap pins in software, and a note on which interfaces the default runtime actually uses.

### Hardware Setup

Numbered steps, one heading each, done before any software setup:

1. Prepare the board: OS image, interfaces to enable (SSH, I²C, camera, serial), and how to connect (`ssh user@host.local`).
2. Wire the hardware: refer to [Wiring](#wiring), and state power and grounding requirements.
3. Calibrate sensors: which routine to run, what to record, and what to verify before each run.

### Software Architecture

Concise and clear. Start with summary bullets:

- **Operating System**, **Language**, **Key Libraries**
- **Runtime Orchestration:** what the entry point or launch file coordinates.

Then the following subsections, as applicable.

#### Key Modules

A list of relative links to each module, script or source file with a one-line description of what it wraps, manages or computes. This replaces a separate Key Files section.

#### Packages and Nodes

For ROS 2 repositories, list each package with a relative link to its README and a one-line description. In a multi-package workspace, group packages as this repository's packages, vendored third-party packages, third-party checkouts (`vcs import`), and patches.

Under each package, give each node a heading with its default runtime name and a one-line description. Include its executable name if different. List publishers and subscribers separately using the exact default topic names and message types. Preserve relative, absolute, and private naming; identify configurable or remapped names when relevant. Use the same format for service servers/clients and action servers/clients where applicable. Include required and broadcast TF transforms where relevant. Include critical frame, timing, or QoS constraints briefly if they are necessary for integration; move complete interface specifications to the package README or `docs/`. Omit automatically generated infrastructure interfaces unless they are relevant. In a multi-package repository, list each main package as a heading with its nodes beneath it, each node with its publishers and subscribers, as in a single-package repository; put full interface specifications in each package's README and link to them.

#### Data Flow

Call architecture diagrams **data flow** diagrams. Embed an SVG from `docs/diagrams/` when one exists. Otherwise use a Mermaid `flowchart` that shows each sensor or input, the module that reads it, and the data passed between modules on the arrows (interface or quantity, for example `I2C`, `"position & velocity"`):

````markdown
```mermaid
flowchart LR
    IMU["BNO055 IMU"] -->|I2C| IMUPY["IMU.py"]
    IMUPY -->|"linear acceleration & orientation"| ODOM["Odometry.py"]
    ODOM -->|"position & velocity"| CTRL["Controller.py"]
```
````

#### Control Loop

The main loop as fenced pseudocode, followed by one sentence on what this repository does and does not implement when relevant. Whether this subsection is standard is an open decision; see [`NOTES.md`](NOTES.md).

#### File Structure

Optional; most useful in large or multi-package repositories. Show the main directory structure in a fenced `text` block, equivalent to `tree -L N` at the root, inside a collapsed `<details>` block. Choose the depth necessary to show the main directories and significant files (usually 2–3). Exclude generated files, caches, and build artifacts:

```bash
tree -L 3 -I 'build|install|log|__pycache__|.git|.venv'
```

### Dependencies

List direct ROS packages, external libraries, system dependencies, and external repositories where applicable. Link key dependencies to their official documentation or upstream repositories. Match `package.xml`, `CMakeLists.txt`, `setup.py`, `requirements.txt` and other applicable manifests. Required dependency installation must be covered in Installation. Do not enumerate all transitive dependencies.

### Quick Start

Optional. The shortest path to a working run on an already prepared machine, one subsection per workflow (for example a laptop workflow for editing and plotting, and a board or robot workflow), as numbered steps.

### Installation and Build

Specify supported environments (with the tested hardware and versions), prerequisites, clone commands, required branches or submodules, external repository imports, `rosdep` dependencies, and any mandatory manual dependency installation. Use numbered steps, one heading each. When a step follows an official guide, say so in an italic line with the link, and end the step with a check that it worked. Include commands with explicit working directories. Provide build and workspace-sourcing instructions and any required build options. Keep the primary installation procedure complete; move optional installation methods and troubleshooting to `docs/`.

### Usage

One subsection per script, executable or launch file, titled with its name and purpose (for example ``### `Controller.py` — main telemetry loop``):

1. One sentence on when and where to run it.
2. The command synopsis in a code block, with optional arguments in brackets.
3. An argument table, always in this form:

   | Argument | Default | Description |
   |---|---|---|
   | `--mode MODE` | `odometry_only` | Navigation pipeline; see the modes table |

4. A table of modes or enumerated values when an argument selects between them (`Mode`, `Description`).
5. **Examples:** a code block of commented example commands.
6. What to expect and how the run ends or is stopped.

Scripts without arguments may share a short subsection. Move extended workflows, tutorials, simulation scenarios, and integration examples to `docs/`.

### Configuration and Launch Files

List relevant files as relative Markdown links, with one-line descriptions. Give launch arguments and essential parameters in an `Argument` / `Default` / `Description` table. Move complete parameter specifications, tuning procedures, and detailed launch behavior to `docs/`.

### Tests

Optional. For each test: one sentence on what it checks, the command, the inputs it uses, and a dated status line. Add a table of result values and their meaning when the tests report them.

### Demonstration Videos

Optional. A table of run, embedded thumbnail linking to the video, and a one-line summary.

### Implementation Status

Optional, dated ("Checked against the code on …"). Where the running system differs from the target design or diagrams, one bullet per component with a bold label.

### Authors and Contributors, References, License

List verified human authors, contributors, and maintainers, then Acknowledgements (team, mentors, sponsors, organizers, communities). Link principal academic papers, original algorithm implementations, third-party repositories, and relevant documentation. Identify upstream implementations and forks accurately. State the actual license and link to its license file (use the correct relative path for multi-package repositories). Preserve third-party licenses and required notices. Detailed literature reviews and derivations belong in `docs/`.

### Related Repositories

Optional. Each companion repository with a link and one line on its role, and where copied documents (diagrams, format guides) are maintained.

## Formatting References

- [Markdown Guide](https://www.markdownguide.org/getting-started/)
- [GitHub Flavored Markdown](https://github.github.com/gfm/)
- [GitHub Mermaid diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
- [Shields.io](https://shields.io/docs/)
- [GitHub Actions workflow status badges](https://docs.github.com/en/actions/how-tos/monitor-workflows/add-a-status-badge)
- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/)
- [ROS 2 package documentation](https://docs.ros.org/en/jazzy/How-To-Guides/Documenting-a-ROS-2-Package.html)
- [REP-149: Package Manifest Format Three](https://www.ros.org/reps/rep-0149.html)
