# External Code Style and Review Conventions

Conventions from an external code review, recorded for comparison with [`code_format.md`](code_format.md). This file is a reference, not part of the standard.

## Formatting

- **Column alignment:** pad `=` signs, import `as` aliases, and the arguments of repeated calls into columns.

  ```python
  import numpy                as np
  import matplotlib.pyplot    as plt

  self.DATA_FOLDER    = os.path.join( self.ROOT_FOLDER , "data"    )   # <repo>/data
  self.RESULTS_FOLDER = os.path.join( self.DATA_FOLDER , "results" )   # <repo>/data/results
  ```

- **Path comments:** each path constant ends with a comment giving its full path from the repository root.
- **Spaces inside brackets:** `int( record[ RecordFields.ID ] )`, `os.mkdir( self.DATA_FOLDER )`.
- **Leading commas** in multi-line lists:

  ```python
  column_names = [ SensorFields.TIMESTAMP
                 , SensorFields.POSITION
                 , SensorFields.VELOCITY
                 ]
  ```

- **Import order:** plain `import x` lines, then `from x import y`, then local imports under a comment marking them as local. Within a group, imports are in lexical order.
- **File header docstring:** `Created on`, `@author`, `@editor`.
- **Docstrings:** NumPy style (`Parameters`, `Returns`, `Raises`).
- **Naming:** snake_case functions named as verbs (`read_port`, `read_arguments`); UPPER_CASE constants and paths held as attributes of a class (`RepositoryPaths().DATA_FOLDER`); CamelCase enumeration classes (`RecordFields`, `RunStatus`).

## Design Rules

- **Type hints and parameter docstrings:** always keep them.
- **Four parameters at most:** with more, or with several of the same type that are easy to swap (`robot_id` and `task_id`), group them into a class.
- **StrEnums for keys:** put DataFrame columns, dictionary keys, API fields and UI component IDs in `StrEnum` classes, so a typo is an error and a key is renamed in one place.
- **One return per function:** set the result before the condition and update it inside; this reduces nesting and makes the return type clear.
- **No unused arguments:** an unused argument suggests behaviour the code does not have.
- **Comment decorators:** say what each decorator's settings are for.
- **Portable code:** match the capitalization of imports to file names (Windows is case-insensitive, Linux is not), and avoid hard-coded platform-specific strings.
- **Paths from the repository root:** find the root once (for example with GitPython, `git.Repo( __file__, search_parent_directories = True )`) and build every path from it; create required empty folders at startup, since git does not track them.
- **Separate runtime data from code:** keep artifacts and runtime data in their own folder, listed in `.gitignore`.

## Repository Practice

- **Main is production code only:** no stubs, abandoned code or archive folders on the main branch.
- **Never commit `__pycache__`** or other caches and build intermediates; the code must run from a clean checkout.
- **Three-branch workflow** for team projects: feature branches merge into `dev`, where conflicts are resolved; `test` holds tests and review; `main` holds reviewed code that passes tests. Too much process for a solo project.
- **Databases:** consider SQLite for tabular, changing data rather than CSV files plus classes; for small data, classes are acceptable.

## Compared with `code_format.md`

- **Already shared:** type hints, NumPy-style docstrings, snake_case names, spaces inside brackets and parentheses, column alignment, and plain `import` lines before `from` imports.
- **Candidates to adopt:** StrEnums for keys, the four-parameter limit, no unused arguments, comments on decorators, paths from the repository root, and no caches or dead code on main.
- **Conflicts with `code_format.md`:** one return per function conflicts with the early-return guard in predicate examples (section 2.5); `code_format.md` governs until a decision is made.
- **Not recommended for the standard:** leading commas in multi-line lists, which `code_format.md` does not use.
