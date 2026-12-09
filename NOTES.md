# Review Notes

Open questions and review notes for the format guides. Add new entries at the top, dated. Mark an item **Decided** once it is settled and the decision is written into the guide.

## 2026-12-09: `readme-format.md` review (hardware projects)

Sources reviewed: Sinkers (`ArcKnight01/Sinkers`, original README, the same as `22BobbyW/Sinkers`), NURobotics-London-UniBots-Robot (original README), traversability (`devel`) and NMPC-WBC-legged-controller (`devel`).

### Keep as standard

- **Hardware Architecture table:** subsystem/component, description and interface columns.
- **Pinout Summary table:** peripheral, pins with `→` mappings and the numbering scheme (e.g. BCM), and notes naming the code variable or argument for each pin, followed by how to remap pins in software.
- **Software Architecture:** Operating System, Language, Key Libraries, Runtime Orchestration and a nested list of subsystem modules, each linked with a one-line description of what it wraps or manages.
- **Demonstration Videos table:** run, embedded thumbnail linking to the video, and a one-line summary.

### Open for decision

- **Control Loop (pseudocode):** liked, but not yet decided whether every hardware README should include it. Questions to settle:
  - Required, recommended or optional for hardware projects?
  - Fenced as `text` or as the language of the code (Sinkers uses `python`)?
  - Should it always be followed by a sentence on what this repository does and does not implement?
- **Other recommendations from the review** (not yet in the guide):
  - A voice and diction section: team voice ("our", "we"), exact names, units and numbers, dated status ("checked against the code on …", "tested: …"), and explaining why.
  - An Implementation Status section: target design vs what runs, dated.
  - A Tests section with per-test status lines and a results table.
  - Usage written per scenario: one sentence on what it does, the command, what to expect, how it ends.
  - Numbered installation steps with a source line and a check after each step.
  - A multi-package Packages section: own, vendored, third-party checkouts, patches.
  - Notes grouped under bold labels: expected errors, unbuildable packages, troubleshooting, lessons learned.
  - Related Repositories and a note on where copied docs are maintained.

### Fixes noticed in the reviewed READMEs (not made)

- NMPC-WBC-legged-controller: `[Coal]()` has an empty link; a missing space in "…combined](…)packages"; the "ROS2 Packages in this Repository" section is not in the table of contents; "Implementation differences" sits between License and Notes.
- traversability: Usage commands hardcode `~/Repos/ROS2/EECE555x_Projects/traversability`; check the spelling of "Jacob Sulliva" in Authors.
- NURobotics: Setup step "6. Run the System" follows step 7 and is not a heading; the clone URL uses the old repository name.
- Sinkers: a stray link is joined to "configuration file" in Setup step 4, and "speedview" in the video table should probably read "speed".

## 2026-12-09: section order and adopted recommendations

- Adopted into `readme-format.md`: Overview then Table of Contents then Description; hardware (Architecture, Wiring, Setup) before software; Packages and Nodes, Data Flow (SVG or Mermaid), Control Loop and File Structure under Software Architecture; Key Modules replaces Key Files; Quick Start; per-script Usage with `Argument | Default | Description` tables; numbered installation steps with checks; Tests; Implementation Status; Related Repositories.
- Still open: the Control Loop decision above, and a voice and diction section.
