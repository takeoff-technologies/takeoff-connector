# Takeoff Technologies

**Your AI designs. Takeoff does the physics.**

This connector lets Claude work inside [Takeoff](https://app.takeoff-technologies.com), the engineering platform for designing and analysing lifting bodies and the craft built around them: hydrofoils, boats, drones, wings and sails. Claude creates and edits the geometry, sets up simulations and reads the results, while Takeoff's physics engine computes every force, polar and equilibrium. Nothing is estimated by the model when Takeoff can compute it.

The connector works on the same session as the Takeoff web app, so every change Claude makes shows up live in the user's browser.

- Server: `https://mcp.takeoff-technologies.com/mcp` (remote, Streamable HTTP)
- Sign-in: OAuth 2.1 with your Takeoff account
- More information: https://takeoff-technologies.com/vortex-mcp/

## Requirements

- A Takeoff account (sign up at https://app.takeoff-technologies.com).
- A plan that includes MCP access (the 3D plan or higher). See https://app.takeoff-technologies.com/upgrade.

## What you can do with it

- **Design**: create projects, wings, hulls, bulbs, sails, tubes and 2D sections, combine them in assemblies, and edit any parameter.
- **Simulate**: set up simulations, operating points and trims, run them and read forces, moments and equilibrium results.
- **Analyse**: get 2D foil polars, fluid properties and wind polars, render the geometry as an image and export meshes.
- **Document**: leave notes, tables and result panels on notebooks inside the project.

## What the tools can do

Most tools only read data or add new things to a project. The ones below change, delete, publish, send data or spend credits. Clients that support tool annotations will see them marked as write or destructive tools, and the most sensitive ones ask for a second, confirming call before they act.

### Delete

- **delete_project**: moves a saved project to the trash. It can be restored for 3 days, then it is deleted for good. On an organisation project this removes it for every member of the organisation. Asks for confirmation first.
- **delete_entity**: deletes a geometry or section from the open project. It can be undone with `undo` while the session lasts. Asks for confirmation first.
- **delete_simulation**: deletes a simulation and its results from the open project. It cannot be undone. Asks for confirmation first.
- **remove_notebook_card**: removes a note, table or panel from a notebook. It cannot be undone.
- **remove_operating_point**, and the remove actions of **edit_simulation_models**, **edit_trim_constraints**, **edit_assembly_members** and the **assembly_*** tools: remove items from a simulation or assembly in the open project.

### Change or overwrite

- **save_project**: writes the open project over its saved version.
- **close_project**: closes the open project; unsaved changes are lost.
- **undo**: reverts the last change.
- **update_entity**, **update_curve**, **set_*** and **edit_*** tools, **make_wind_polar**, **run_simulation** and **set_simulation_graphs**: change values in the open project or replace earlier results. These changes stay in memory until the project is saved.

### Publish (changes who can see a project)

- **publish_project**: publishes the open project to Takeoff's public catalogue, where any Takeoff user can view and copy it, with its name, description, licence and author. It publishes the project as it is in memory, including unsaved changes and simulation results. Asks for confirmation first. It can be taken down from the Projects page in the Takeoff web app, or by writing to support@takeoff-technologies.com.

### Send data

- **report_bug**: sends a short bug report (a title and a description, with nothing from the user's project) to the Takeoff team. Claude only calls it after asking the user and getting a yes.

### Spend credits

- **run_section_optimization**: runs a 2D section optimisation, which spends credits from the user's Takeoff balance. The first call only returns the cost and the balance; nothing runs until a second, confirming call. Failed runs are refunded automatically.

No tool makes payments, buys anything, or changes sharing or access permissions on projects or accounts.

Some internal tools used by Takeoff staff exist on the server but are hidden from customer accounts.

## Privacy and support

- Data stays in Takeoff's EU servers. Takeoff does not train models on user data.
- Privacy policy: https://takeoff-technologies.com/privacy-policy/
- Support: support@takeoff-technologies.com

## Licence

The files in this repository are released under the MIT licence. The Takeoff platform and its server are proprietary.
