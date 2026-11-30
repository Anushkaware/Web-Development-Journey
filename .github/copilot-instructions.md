# Repository Instructions

## Project shape

This is a static HTML/CSS practice repository, not an application or framework project. There is no `package.json`, build system, bundler, test runner, or lint configuration.

- Root-level `.html` files are standalone exercises and examples (HTML basics, forms, assignments, and a portfolio).
- `CSS/` contains CSS chapter exercises. Most pages are paired by basename, such as `CSS/flex.html` with `CSS/flex.css` and `CSS/grid.html` with `CSS/grid.css`.
- Root-level images such as `iam.jpeg.jpg` and `butterfly.jpeg` are used directly by HTML through relative paths.
- The HTML files contain extensive lesson comments and exercise prompts. Preserve those comments unless the user explicitly asks to turn a demo into a cleaned-up implementation.

## Running and validation

There are no build, test, or lint commands.

- Open an individual HTML file directly in a browser, or serve the repository root with any static HTTP server.
- For example, if Python is installed: `python -m http.server 8000`, then open `http://localhost:8000/<file>.html`.
- Validate changes in the browser by opening the exact page being edited. Use browser developer tools for layout and console checks.
- There is no single-test command because no test framework is configured.

## CSS and HTML conventions

- Keep demonstrations small and standalone. Do not introduce frameworks or dependency management unless the task explicitly asks for a larger application.
- When editing a page in `CSS/`, update the corresponding stylesheet in the same directory using the existing relative `<link rel="stylesheet" href="...">`.
- Preserve existing exercise structure and IDs/classes used by the demo instead of refactoring many files together.
- Root pages link to root-relative assets (for example `iam.jpeg.jpg`) and `CSS/` pages link to their sibling stylesheets.
- File and heading names are often descriptive of lesson topics (`flex`, `grid`, `assignment2`, `inheritance_demo`) rather than application components.
- Several files use inline styles or element IDs/classes for a focused example; match the local style rather than centralizing it across unrelated exercises.
