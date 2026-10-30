CAD software requirements
* Need GUI support.
* Open source(as we may need to extend GUI interface) 
* Fully parametrised to enable creation of MCP server  

Findings
| CAD Software | URL | MCP Server | Open Source | GUI Support | Parameterised | Comments |
|---|---|---|---|---|---|---|
| **FreeCAD** | https://github.com/FreeCAD/FreeCAD | https://github.com/neka-nat/freecad-mcp | Yes | Full GUI with click-and-drag modeling | Yes | Building takes about 1 hour and uses a lot of RAM, which can be an issue when running a local model. Need to look for lightweight alternatives. |
| **OpenSCAD** | https://github.com/openscad/openscad | Community servers exist (not linked here) | Yes | Partial: code editor with live 3D preview, no click-and-drag | Yes | Very small download. Architect edits numbers in the script rather than dragging shapes. |
| **CadQuery** | https://github.com/CadQuery/cadquery | https://github.com/rishigundakaram/cadquery-mcp-server | Yes | No native GUI, view-only through add-on viewers | Yes (Python code) | Headless and lightweight. Good for agent-driven generation and spec checks. |
| **build123d** | https://github.com/gumyr/build123d | Not verified | Yes | No native GUI, view-only through add-on viewers | Yes (Python code) | Similar to CadQuery, with a cleaner Python API.  |
| **Onshape** | https://www.onshape.com | https://github.com/hedless/onshape-mcp | No (free tier available) | Full GUI in the browser | Yes | Nothing heavy to download, so it's light on local RAM. MCP setup takes some effort, and free-tier documents are public. Hoewver we cannot extend GUI to enable agent interaction |
    