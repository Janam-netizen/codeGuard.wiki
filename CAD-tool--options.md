CAD software requirements
* Need GUI support.
* Open source(as we may need to extend GUI interface) 
* Fully parametrised to enable creation of MCP server  

Findings
| CAD Software | URL | MCP Conversion | Open Source | GUI Support | Comments |
|---|---|---|---|---|---|
| **FreeCAD** | https://github.com/FreeCAD/FreeCAD | Existing server: https://github.com/neka-nat/freecad-mcp | Yes | Full GUI with click-and-drag modeling | Building takes about 1 hour and uses a lot of RAM, which can be an issue when running a local model. Need to look for lightweight alternatives. |
| **OpenSCAD** | https://github.com/openscad/openscad | Yes (parameterised). Community servers exist, link not verified | Yes | Partial: code editor with live 3D preview, no click-and-drag | Very small download. Architect edits numbers in the script rather than dragging shapes. |
| **CadQuery** | https://github.com/CadQuery/cadquery | Existing server: https://github.com/rishigundakaram/cadquery-mcp-server | Yes | No native GUI, view-only through add-on viewers | Headless and lightweight. Good for agent-driven generation and spec checks. |
| **build123d** | https://github.com/gumyr/build123d | Yes (parameterised). Servers reported in comparison articles, link not verified | Yes | No native GUI, view-only through add-on viewers | Similar to CadQuery, with a cleaner Python API. Headless and lightweight. |
| **Onshape** | https://www.onshape.com | Existing server: https://github.com/hedless/onshape-mcp | No (free tier available) | Full GUI in the browser | Nothing heavy to download, so it's light on local RAM. MCP setup takes some effort, and free-tier documents are public. |