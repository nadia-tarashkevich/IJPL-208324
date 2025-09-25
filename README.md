Unity + .NET Repo

This repository now has a Unity project at the repository root, alongside the ConsoleApp1 .NET sample.

How to open the Unity project
1. Open Unity Hub.
2. Click "Open" and select the repository root folder (the one that contains Assets, Packages, ProjectSettings).
3. After opening, look under Assets/Scenes for SampleScene.unity and under Assets/Shaders for the three example shaders.

Notes
- The nested UnityExampleProject folder still exists (original copy). The root-level Unity project is the one you should open in Unity Hub to see assets in the Project window.
- The project targets the Built-in Render Pipeline and includes only minimal packages in Packages/manifest.json.
- Unity will generate .meta files and may update project settings on first open to match your editor version.
