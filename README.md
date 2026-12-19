# GitHub Tools

A collection of standalone, browser-based utilities for managing GitHub repositories and workflows.

**Live Index:** [https://netguycode.github.io/tools/](https://netguycode.github.io/tools/)

## Available Tools

| Tool | Description | Link |
| :--- | :--- | :--- |
| **GitHub Mass Repository Deleter** | Select and delete multiple GitHub repositories in bulk directly from your browser. | [Launch Tool](https://netguycode.github.io/tools/github_mass_repository_deleter.html) |

## Adding a New Tool

1. Add the new `.html` tool file to the repository root.
2. Add an entry for the tool in the `tools` array inside `index.html`:
   ```javascript
   {
     name: "Tool Name",
     filename: "your_tool.html",
     url: "https://netguycode.github.io/tools/your_tool.html",
     category: "Category",
     description: "Brief description of what the tool does."
   }
   ```
3. Add a corresponding row to the **Available Tools** table in this `README.md`.
