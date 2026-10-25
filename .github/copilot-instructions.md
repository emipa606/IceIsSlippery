# GitHub Copilot Instructions for RimWorld Modding Project - Ice Is Slippery

## Mod Overview and Purpose

**Mod Name:** Ice Is Slippery  
**Author:** Mlie  
**PackageId:** Mlie.IceIsSlippery  

**Purpose:**  
The Ice Is Slippery mod adds functionality to the RimWorld game, where walking on icy surfaces introduces a risk of falling for pawns. If a pawn falls, it will take a little while to get back up. This mod provides options to set the risk of falling and select the types of pawns that should be affected. By default, only humanoid pawns are at risk of falling.

## Key Features and Systems

1. **Ice Detection:**
   - The mod identifies cells with icy terrain and manages them accordingly.

2. **Pawn Risk Management:**
   - Pawns have a risk of falling when walking on icy surfaces.
   - The mod allows for customization of the risk level and which types of pawns are affected.

3. **Hediff System:**
   - The mod introduces a new hediff called `Hediff_OnIce` that affects pawns when they fall on ice.

4. **Compatibility with Other Mods:**
   - The mod is compatible with various other mods that add ice terrain, such as Nature's Pretty Sweet, Water Freezes, Celsius, Fishing-ReWork, Rimedieval - Ice Revamped, and SZ_StonesAndTerrains.

5. **Configuration Options:**
   - Settings can be adjusted to control the mod's behavior, such as resetting the configuration to default values.

## Coding Patterns and Conventions

1. **C# File Structure:**
   - The mod consists of several C# files, each responsible for different aspects of the mod's functionality.

2. **Class Hierarchy:**
   - The mod uses a class-based structure with classes such as `IceWatcher`, `SlipperyTerrain_ModExtension`, `IceIsSlippery`, `Hediff_OnIce`, and `IceIsSlipperySettings`.

3. **Member Functions:**
   - Member functions within these classes handle specific tasks, such as initializing, updating, and detecting icy terrain.

4. **XML Integration:**
   - XML files are used to define mod-specific data such as hediffs and patches.

5. **Harmony Patching:**
   - The mod uses Harmony patching to modify existing RimWorld game mechanics without altering the original codebase.

## XML Integration

1. **Hediff Definitions:**
   - `HediffOnIce.xml` defines the `HediffDef` for the `Hediff_OnIce` hediff, which is applied to pawns when they fall on ice.

2. **Patch Definitions:**
   - Various patch files (e.g., `NaturesPrettySweet.xml`, `Permafrost.xml`) are used to extend the mod's functionality to support additional mods that add ice terrain.

3. **Mod Extension:**
   - `SlipperyTerrain_ModExtension.cs` is used to define custom properties for slippery terrain.

## Harmony Patching

1. **Harmony Patches:**
   - The mod uses Harmony to patch existing RimWorld functions, allowing for custom behavior when pawns interact with icy terrain.

2. **Patch Implementation:**
   - Patches are implemented in C# files and applied during the mod's initialization.

## Suggestions for Copilot

1. **Code Generation:**
   - Use Copilot to generate code snippets for new features or enhancements to existing functionality.

2. **XML Defs:**
   - Use Copilot to help create or modify XML definitions for new hediffs or patches.

3. **Harmony Patches:**
   - Use Copilot to assist in generating Harmony patches for modifying existing game mechanics.

4. **Documentation:**
   - Use Copilot to generate documentation or comments for new code or modifications to existing code.

5. **Testing:**
   - Use Copilot to generate test cases or unit tests for new features or bug fixes.

By following these guidelines, you can effectively leverage GitHub Copilot to enhance and maintain the Ice Is Slippery mod for RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

