# Xogot Mac Preview Release Notes

Release notes for our preview release of Xogot for Mac.

The Mac preview is still early, and some areas are incomplete or
expected to change. These notes are intended to help testers understand
what to try, what to expect, and where feedback will be most useful.

# Differences and Known Limitations

Please see the document <doc:Differences-Mac> for information about the
differences between Godot on Mac and Xogot.

The current Mac preview has the following known limitations:

- The Profiler detail page is incomplete.

# Releases

# Xogot macOS Release Notes

Each build below lists changes since the previous Mac build on the same
branch. Builds 2429, 2466, and 2492 are on `testflight-mac`. Builds 2430,
2442, 2468, 2471, 2475, 2482, and 2493 are on `testflight-mac-4.8`.

## Build 2683

### Improvements

- Fine tuned the **New Project** window to use a popover for additional information and adjusts the initial window size.

- Xogot’s built-in coding agent has been updated to PiSwift 1.10.0, including improved model identification in durable agent sessions.   This includes support for GPT Astra 6.3

## Bug fixes

- Fixed durable coding-agent conversations losing the useful results from direct `xo_*` tool calls. Scene/project inspection data is now passed back to the model, while screenshots and other embedded images are attached as images rather than dumped as base64 text into the conversation.

## Build 2679

### Improvements

- The **New Project** dialog now lets you choose the renderer your game will start with: **Forward+**, **Mobile**, or **GL Compatibility** and you can toggle whether to setup Git for you at that point or not

- Scripted project creation supports renderer selection and optional Git setup: use `--new-project <path>` with `--renderer mobile`, `--renderer compatibility` (or `gl_compatibility`), and `--git` / `--no-git`.

- Project names containing quotes or backslashes are now written safely into `project.godot`, and newly created projects include an `.editorconfig` like projects created by Godot itself.

### Bug fixes

- Creating or enabling Git for a folder that is already inside a Git worktree now recognizes the existing repository rather than treating the folder as a new standalone repository.

- The New Project workflow rejects `.` and `..` as project names, preventing accidental creation in an unexpected directory.

- The New Project sheet cannot be dismissed or cancelled while files are actively being created, avoiding partially abandoned project-creation runs.


## Build 2675

### Improvements

- **Code folding is now a configurable editor preference.** 

- **GitHub connection failures provide more useful diagnostics.** When Git operations fail over HTTP, Xogot can surface the server’s response rather than a generic transport failure. GitHub personal-access tokens that lack the required `repo` scope now produce a clear warning, and rate-limit responses are distinguished from invalid credentials.

### Bug fixes

- **3D Environment Sky Energy no longer snaps back while dragging the slider.** Adjust the Sky Energy value in the 3D settings and verify that the slider stays under your pointer and the preview retains the value you set.

- **Editor session state no longer dirties `project.godot` on routine use.** Open script and shader tabs, breakpoints, and their disabled state are now stored in the project’s untracked `.godot/editor/xogot_editor_state.cfg` file instead of `project.godot`. Existing project state is migrated automatically, keeping commits free of per-user editor noise. #3600

## Build 2658

### Improvements

- **Conditional breakpoints are now available in the script editor.** Right-click a gutter breakpoint and choose **Add Conditional Breakpoint…** or **Edit Breakpoint…**, then enter an expression that must be true before execution stops. This works across GDScript, Swift, and C#/.NET debugging. Try putting a breakpoint inside a busy loop and stopping only when a counter reaches a specific value, or when an object property matches the case you are chasing.

- Xogot’s MCP tools now explicitly recognize Godot projects and direct connected AI clients to operate through Xogot rather than using the Godot command line or editing project files directly.

### Bug fixes

- Fixed shutdown-time Godot errors that could be reported when closing the macOS editor after using the debugger, Modeler export tools, Skeleton3D, or Modeler gizmos. Xogot now avoids trying to unregister native plugins that Godot has already released.

- Fixed a null-camera crash path when a camera override is configured before the scene root enters the tree. #3596

## Build 2646

### Improvements

- **Inspector resource workflow:** Creating a resource from a property’s **New…** menu now opens that resource directly in the Inspector, making it easier to configure immediately. This applies to node properties while leaving scripts, shaders, arrays, dictionaries, metadata, remote inspection, TileSet, and import settings behavior unchanged. (#3413)

## Build 2644

### Improvements

- **Texture preview details:** The texture preview now shows an optional information overlay with the texture dimensions, format, mipmap count, and memory usage. Use the info button to hide or show the overlay. Memory reporting includes mipmaps. (#3416)

- **Modeler edge selection is much easier to see**: hovered edges use a bright cyan preselection color and are drawn 3× thicker; selected edges are drawn 2× thicker. Test this with editor colors enabled, including on mesh outer edges. (#3482)

### Bug fixes

- **Notification placement is configurable and safe on iPhone/iPad**: choose from three positions at the top or bottom of the editor. Bottom notifications stay above the bottom panel, undo/redo controls, and tab bar, and follow the panel when it moves. (#3366)

- Fixed an editor crash when a project stops very early during startup—for example, on a GDScript parse error—while the debugger’s camera override is being activated. #3596

- Fixed code-completion rows being inserted on the first click when the row was already selected. A completion now requires a second click on that same row, as intended.

- Stopped spurious “Background state is not supported by this display server” errors from appearing twice in the Output panel whenever a debugger redraw occurs while execution is paused.

## Build 2622

### Improvements

- **External agents in the Xogot chat**: you can now chat with an external coding agent, such as Claude Code, Codex, or Gemini CLI, in the same chat as the Built-in AI. Xogot starts the agent on your Mac and speaks to it through the Agent Client Protocol (ACP). The agent uses its own account and models, and Xogot gives it the Xogot editor tools, so that it can examine the open scene, edit nodes, and run your project. See <doc:External-Agents>.

    - Add agents in **Editor Settings > AI > External agents > Agents in Xogot Chat**. Select **Browse Agents…** to add an agent from the ACP registry, or **Add Agent…** to enter a command yourself. **Test Connection** shows each step of the connection and a protocol trace.
    - Start a conversation with **File > New > New Conversation With**, or with the new conversation button in the sidebar. Xogot remembers the agent that you used last.
    - Before Xogot runs an agent that uses `npx` or `uvx` for the first time, it shows the package and the command and asks you to confirm.
    - The controls of the agent, such as its model and mode, show below the message field. You can send messages while the agent works; Xogot sends them when the agent completes its turn, or immediately with **Stop and Send**.
    - **Xogot Editor Tools** sets what the agent can do with the Xogot editor tools: **Ask**, **Accept Edits**, **Read only**, or **Allow all**. Xogot asks before protected operations. This setting does not limit the agent's own file edits and shell commands.
    - If an agent is not signed in, select **Open in Terminal** to run its sign-in command, then **I've Signed In**.
    - **Restore Files to Before This Message** also works in agent conversations, and Xogot tells the agent that the files changed.

-  **External agents Skill Update**: We now have a more efficient system for token usage for external agents, similar to the system that we use on iOS.   It still uses the same SKILL.md integration route, but now get access to a dynamic MCP server that supports `codemode` See <doc:integrating_with_ai_tools>.

- **Restart directly after changing Project Settings.** When a setting requires a restart, Project Settings now presents a restart banner with **Save & Restart**, so you can apply the change and get straight back to testing without manually quitting and reopening the editor.

- **Assistant notifications and alerts**: You can now configure how notifications are delivered (positions) but for Agent Coding and you can fine tune what to do when the assistant needs input, it completed or is working.

- **Modeler workflow refinements.** The 3D editor menu can add meshes, the Modeler toolbar stays visible above the bottom bar, and vertex elements are easier to see. New dissolve commands are available for editing mesh topology; try them on a selected set of vertices or edges.

- **Clearer BlendSpace 1D labels.** Animation BlendSpace 1D now shows animation names where possible instead of long resource paths.

- **More reliable Swift scripting and engine lifecycle.** Updated SwiftGodot improves object lifetime handling, array-return safety, signal awaiting, generated editor documentation, and shutdown behavior for Swift-based extensions.

### Bug fixes

- Fixed a macOS hang in the Inspector layout when opening **Project Settings**.
- Fixed the **Attach/New Script** sheet changing size unexpectedly on macOS; it now remains fixed while you fill it out. #3363
- Fixed macOS text-field crashes caused by invalid `String.Index` selections.
- Fixed an engine crash related to reloading GDScript code that uses packed arrays. #3587
- Fixed **Clean** (⇧⌘K) so it clears the project cache and restarts the editor correctly. #3415
- Fixed mouse-move handling on multi-display Mac setups and reduced associated IPC activity.
- Fixed embedded macOS accessibility queries, stale `AnimationPlayer` pointers, and several embedded-engine startup/shutdown failure paths.
- Fixed failed asset imports not retrying after their source file changes.
- Fixed the editor code font-size preference after the setting was renamed. #3450
- Fixed 2D resize and anchor handles so their hit targets scale correctly with the editor scale. #3430
- Fixed native game file dialogs on macOS. #542


## Build 2603/2604

### Improvements

- **Detachable Bottom panels**: you can now selectively detach most of the bottom panels in Xogot, so you get additional space to work with.   The detachable panels now get an icon for it on the dividing line. 

- **Performance**: we landed our latest set of improvements to reduce CPU and battery life.   Godot tends to do a lot of work when idling, and we have eliminated most of the busy work that was not doing anyhing other than burning CPU cycles and energy.

- **Destination Picker** now opens with cached simulator destinations immediately, then shows a clear scan cue while it refreshes available devices.

### Bug fixes

- Fixed Cmd-W after closing the last editor tab so it follows the standard window-close flow, including preserving the app and Assistant windows if you cancel an unsaved-changes prompt. #3563

- Fixed Modeler’s **Inset Faces** controls: the panel now reports the maximum usable inset width, clamps typed values to it, and opens successfully when a remembered width is too large for the current selection. #3489, #3488

- We now check games before launching for common errors, it is a slightly better improvement than getting a console error plus a popup.

- Fixed the New Folder dialog in the macOS folder bar so its name field receives focus automatically. #3525

- Improved the progress overlay window on MacOS, it now uses the same approach we used on iOS - it is more resilient.

- Improved CoreAudio idle handling so audio can sleep when unused and wake promptly when playback starts, reducing unnecessary background work.

## Build 2581

### Improvements

- **3D Toolbar Refactoring:** 3D Select, Measure (Godot 4.7+), and List Nodes are now grouped under a long-press menu on the first Transform tool. This frees three toolbar slots; verify the long-press menu and the conditional Components button in Ruler mode.

- **Modeler selection workflow:** Add to Selection now stays enabled across multiple touch selections until you turn it off, instead of reverting after the first selection. Extrude on Next Drag remains a one-shot option. **#3475**

- **Modeler precision for small shapes:** Parametric shapes now use scale-relative minimums, preventing tiny models from collapsing or producing unusable geometry. Test creating and editing very small cubes, cylinders, and other parametric shapes. **#3527**

- **Modeler preferences persist:** Orientation and X-Ray changes made through shortcuts are now saved and restored. Also verify the updated separation between Editor Settings, Action Options, Selection & Handles, and action-scoped live-bar Reset.

- **Clearer collision-tool guidance:** `xo modeler action` and `xo modeler actions` now explain that `setCollider` and `setTrigger` create invisible collision/trigger volumes, and show how to create visible collision or add collision to an existing mesh.

- **Clearer signing diagnostics:** When the selected development team or App Store Connect credentials do not match available certificates, signing errors now show the relevant team IDs and certificate details to help identify the mismatch.

## Bug fixes

- **macOS editor stability:** Godot frames now run after AppKit finishes its layout flush, preventing a re-entrant layout crash. Frame updates are also more resilient when moving between displays, opening menus or modal panels, and minimizing or hiding the editor.
- **Deployment sheet stability:** Deployment sheets and alerts no longer trigger AppKit constraint loops or leak sheet navigation UI into the editor toolbar. **#3551**
- **Deployment workflow fixes:** Saving an export preset no longer cancels an in-progress deployment; dismissing or failing device pairing allows another attempt; pending Web-template installation requests are preserved; and Clean Build now shows progress while preventing Run from interrupting it. **#3551**
- **Safer editor teardown:** Export/run destination menus and deployment actions no longer call engine APIs after the Godot editor has been destroyed, avoiding teardown crashes and stale deployment state. **#3550**
- **Modeler bevel crash fixed:** Running the `xo` Modeler bevel command no longer crashes while building its argument options. **#3526**

## Build 2571

### Improvements

- Skeleton3D’s **Create Physical Skeleton** command is now available in the
  Swift editor port. Select a rigged Skeleton3D and use the command to generate
  a `PhysicalBoneSimulator3D`, physical bones, capsule collision shapes, and
  appropriate pin joints; the operation participates in Undo/Redo. The editor
  now explains why it cannot proceed for an empty skeleton, a skeleton outside
  the scene tree, or a rig with no parented bones.

- The **Integrate → Commit…** menu command now takes you directly to Source Control and opens the commit composer for the project’s root repository, so staged work is ready to describe and commit.

- The AI button now sits beside the scene selector in the Mac toolbar, rather than being separated from it across the toolbar.

- New Project remembers the last location chosen on macOS, making it quicker to create several projects in the same workspace.

- In the AI composer, **Shift-Return** now inserts a newline instead of submitting the prompt. This also preserves normal editing behavior for selections, undo, and input methods.

- Version information can now be selected and copied.

### Bug fixes

- #3547 Fixed failures while opening scripts or moving/reparenting nodes beneath controls that create internal children, such as `ScrollContainer`. Script lookup no longer hits “index out of bounds,” and moves/reparents use the same child indexing as Godot rather than appearing to succeed after a failed operation.

- #3543 Fixed a crash in multi-instance editor automation for file moves, renames, and removals performed through `xo`.

- Fixed audio mute state not carrying over when you muted audio before pressing Play; newly launched games now start muted as expected.

- Skeleton3D viewport editing is more robust when switching between skeletons or editing a rig: bone handles and selection stay tied to the active skeleton, stale selection is cleared after bone reordering, gizmos refresh after rest-pose changes, and state is cleaned up when a skeleton leaves the tree.

- Fixed stale property-editor rows being used by the Modeler editor.

## Build 2557 

### Improvements

- **A rebuilt Inspector experience.** The Inspector now hosts Godot editor-plugin controls directly alongside Xogot’s native controls, rather than relying on harvested Godot widgets. Exercise it with everyday scene editing: select nodes and resources, edit properties, expand embedded resources, and use specialized editors for curves, gradients, GradientTexture2D, StyleBoxes, fonts, meshes, textures, viewport previews, and AnimationTree Tree Root.

- **More capable graph editors.** Graph canvases have a dot grid, mouse-wheel zoom, compact node cards at low zoom, restored canvas position, cleaner wiring and node menus, a single header row, and keyboard focus support for canvas shortcuts. Try navigating with **N** and **F**, zooming, reconnecting wires, and reopening a graph after moving around it.

- **Built-in AI agent skills are manageable from Settings.** Browse available skills, install them, and turn them on or off for the built-in agent. #3432

- **Expanded `xo` automation for Mac.** The command-line agent interface can now move, rename, and remove project files; step game frames; inspect live resource graphs; create, validate, and patch shaders; create and edit VisualShader graphs; bake and query navigation; generate collision shapes; and work with theme resources and builder-related targets. These additions make it practical to test richer editor automation workflows end to end.

- **Git workflows are more complete on Mac.** You can clone repositories from the Git actions menu, check out remote branches as tracking local branches, pull and push from the branch menu, and force-delete unmerged branches. Clone flows now handle repositories containing multiple projects or projects inside a subfolder, and prompt for a Git name and email when needed.

- **Improved access and sign-in flows for Git.** GitHub and other Git servers have clearer sign-in handling, HTTPS-only credential flows where appropriate, better GitHub error details, SSH-key ordering, and account-name presentation.

- **Project and editor polish.** The Game Library’s Select control is integrated into its toolbar group, its menus have titles, and external scene-file changes are noticed even when the replacement has an older timestamp. #3396

- **Modeler improvements.** Add meshes from the 3D editor menu, place shapes immediately, use **Option-Shift-K** regardless of focus, and access improved vertex visibility and dissolve options.

### Bug fixes

- **Clean now actually gives a project a fresh start.** **⇧⌘K** clears the project cache and restarts the editor as well as cleaning, resolving stale-cache problems. #3415

- **Fixed a macOS layout hang when opening Project Settings.**

- **Fixed editor-theme code-font replication** so it reads the renamed code-font-size setting. #3450

- **Inspector review and regression fixes.** Addressed issues uncovered by dedicated end-to-end Inspector tests, including behavior around embedded plugin controls and the new Inspector surface.

- **Safer Git/editor refreshes.** The editor rescans project changes after Git operations in order, reducing stale file and scene state after branch, clone, and repository changes.

## Build 2521 

### Improvements

- Improved the export upload failure screen: when App Store Connect rejects an upload, Xogot now shows Apple’s specific rejection reason alongside the general error. For example, a duplicate build upload can identify the previously used bundle version instead of only reporting that a value was already used. #3420


## Bug fixes

- Fixed a potential crash or broken embedded popup when a Godot popup window closes and is immediately reopened. Popup teardown is now safely delayed and cancelled if that same popup reappears, so rapidly opening and closing menus or dialogs should remain stable.

- Fixed popup and embedded-game attachment handling after a Godot window has already been freed, preventing Xogot from trying to reconnect a stale native window.

## Build 2507 (4.8: 2511)

### Improvements

- **Godot 4.8:** Xogot now runs on the Godot 4.8 engine line. Test opening existing projects, editing scenes, and running games in the embedded Game view.

- **Scene Paint 2D:** Paint scenes directly from Xogot’s 2D toolbar. #2532

- **Project maintenance:** Build, Clean, and Rebuild are always available, and Clean works for every project. Test each action across project types. (#3034)

- **Publishing diagnostics:** App Store Connect upload failures now show the reason returned by App Store Connect, making rejected uploads easier to diagnose.

- **Output diagnostics:** Error details now have a Copy button. (#3458)
- **Native game file dialogs:** Games running on macOS can use native file dialogs. #542

### Bug fixes

- **2D canvas handles:** Resize and anchor handles now remain easy to target when the editor is scaled. #3430
- **Embedded game launching:** Fixed macOS embedded games not starting correctly when launched without a window ID, and use the correct embedded display server.
- **Multi-display mouse input:** Fixed mouse-move events for games on multiple displays.
- **Universal exports:** Fixed Universal macOS exports selecting the runtime from the wrong build configuration.
- **Scene tree drops:** Fixed file drops and node rearrangement being silently ignored on Godot 4.8.
- **Project-version warnings:** Opening a project now compares it with the actual engine version in the installed Xogot build.
- **Editor startup errors:** Startup failures are reported reliably instead of being lost during a SwiftUI update.
- **Engine lifecycle:** Fixed repeated run/stop and failed-launch cleanup issues that could leave an embedded engine instance in a bad state.
- **Game file dialogs:** Fixed the callback argument passed back from game file dialogs.

## Build 2493 (`testflight-mac-4.8`)

### Improvements

- Improved `xo` feedback when it controls a running game, including from the
  Coding Assistant.

### Bug fixes

- Fixed accessibility queries in embedded Mac games and a stale
  AnimationPlayer reference.

## Build 2492 (`testflight-mac`)

### Improvements

- Improved `xo` feedback when it controls a running game, including from the
  Coding Assistant.

- Coding Assistant now gives a conversation a title after the first message.

- Xogot can open more files in large projects.

### Bug fixes

- Fixed saves when a project directory is read-only but the target file is
  writable.

- Fixed mouse movement in embedded games across multiple Mac displays.

- Fixed several engine memory leaks.

## Build 2482 (`testflight-mac-4.8`)

### Improvements

- Coding Assistant now gives a conversation a title after the first message.

- Xogot can open more files in large projects.

### Bug fixes

- Fixed saves when a project directory is read-only but the target file is
  writable.

- Fixed mouse movement in embedded games across multiple Mac displays.

- Fixed the display setup used to start an embedded Mac game.

- Fixed several engine memory leaks.

## Build 2475 (`testflight-mac-4.8`)

### Bug fixes

- Fixed an embedded Mac game startup check that used the display driver
  instead of the embedded game setting.

## Build 2471 (`testflight-mac-4.8`)

### Bug fixes

- Fixed embedded Mac games that failed to start without a window ID.

## Build 2468 (`testflight-mac-4.8`)

### Improvements

- Updated this preview line to Godot 4.8 beta 2.

- Coding Assistant conversations now remain available after an app restart
  and use a native Mac transcript.

- Added a keyboard shortcut for a new Coding Assistant conversation. #3444

- The Modeler now lets you select and drag mesh elements in the 3D editor.
  Its gizmo appears after you choose Make Editable. #3451

- AnimationPlayer uses more compact rows with consistent track heights. #2728

### Bug fixes

- Fixed Asset Store installs that removed the add-on's root folder. #3445

- Fixed a crash when closing a project.

- Fixed game launches that failed without a useful error message.

## Build 2466 (`testflight-mac`)

### Improvements

- Added a Terminal tab to the Mac bottom bar and enabled the Asset Browser.

- Coding Assistant conversations now remain available after an app restart
  and use a native Mac transcript.

- Added a keyboard shortcut for a new Coding Assistant conversation. #3444

- The Modeler now lets you select and drag mesh elements in the 3D editor.
  Its gizmo appears after you choose Make Editable. #3451

- AnimationPlayer uses more compact rows with consistent track heights. #2728

### Bug fixes

- Fixed Asset Store installs that removed the add-on's root folder. #3445

- Fixed a crash when closing a project.

- Fixed game launches that failed without a useful error message.

## Build 2442 (`testflight-mac-4.8`)

### Improvements

- Added a Terminal tab to the Mac bottom bar and enabled the Asset Browser.

- Updated the Coding Assistant's default models and added a disclosure
  message. #3431

### Bug fixes

- Fixed a Coding Assistant command that could not access the network. #3437

- Fixed an editor update that could start a second engine instance.

## Build 2430 (`testflight-mac-4.8`)

### Improvements

- Added Scene Paint 2D tools to the 2D toolbar, including painting, an
  eyedropper, pinning, and snap modes. #2532

- Project Manager now shows which Godot version last edited each project. #2753

- Coding Assistant conversations now keep their selected thinking effort
  after an app restart or model change.

- AI Settings now identifies expired sign-ins and offers a way to sign in
  again. #3407

- Xogot keeps the screen awake during active work.

### Bug fixes

- Fixed a crash when switching scene tabs quickly and prevented a new scene
  with a custom root from replacing edits in another tab.

- Enlarged the 2D resize and anchor handles' hit areas at higher editor
  scales. #3430

## Build 2429 (`testflight-mac`)

### Improvements

- Added Scene Paint 2D tools to the 2D editor toolbar for Godot 4.7 and later,
  including painting, eyedropper, pinning, and snap modes. #2532

- Project Manager now shows whether a project was last edited with an older or
  newer Godot version. #2753

- AI Agent conversations preserve their requested thinking effort across
  restarts and model changes.

- AI Settings now reports expired OAuth sign-ins and offers a direct
  reauthentication option. #3407

### Bug fixes

- Fixed crashes when switching scenes while the AI Agent was active.

- Fixed a crash when rapidly switching scene tabs by deferring scene-tree
  scrolling with stable object IDs.

- Fixed new scenes with custom roots being inserted into the wrong tab and
  overwriting existing edits; duplicate scene paths are now rejected.

## Build 2410

### Improvements

- AI Agent now has support for the  structured `ask_user` prompts for the
  built-in agent, including multi-question forms, custom answers, notes,
  cancellation, and chat follow-up.

- Improved AI prompt cards and prompt presentation, and refreshed model names
  and organization.

- Improved device discovery by hiding `devicectl` devices without a live tunnel.

### Bug fixes

- Fixed a debugger issue where remote polling continued after the game stopped
  responding.

- Fixed a crash when the debugger stopped and the scene was deleted.

- Fixed a macOS Sequoia text-field selection race.

- Improved the Modeler with safer lightmap UV handling

- Fixed the Mac inspector tab bar requiring a second click to switch tabs.

### 4.8 build

- Fixes a handful of regression from patches that we missed when upgrading th
  eengine to 4.8

## Build 2390

### Improvements

- Inspector performance: found a couple of nice SwiftUI optimizations that speed
  up our inspector refresh.

- "My Mac" deployments now retain Development signatures and support the fast
  deployment path for projects with entitlements.

- Export file pickers now accept `.entitlements` files and open at the current
  path.

- Plugins now preserve the add-on folder’s case when enabling plugins.

- Duo: layout fixes for the launch screen
  (#3398)

## Bug fixes

- Fixed launches without macOS activation opening no editor window, which could
  leave `xo` stuck importing.

- Fixed "My Mac" deployments losing entitlements such as Game Center and iCloud.

## Build 2368

### Improvements

- **A smoother Mac export workflow:** export routing and option handling were
  reworked, advanced export and signing data now flow through consistently, and
  macOS compatibility checks were tightened. PKG exports are now explicitly
  supported.

- **A redesigned games.xogot.com export sheet** makes it clearer what will be
  exported and how the result will be delivered (#3253).

- **Native game file dialogs** are now used for opening and interacting with
  files from exported games, with improved file-access bridging (#542).

- **Inspector file paths are easier to edit:** Mac users can type or paste paths
  directly into file-path properties (#3390).

- **Animation editing is clearer:** BlendSpace 1D entries show the animation’s
  friendly name when available instead of exposing only its resource path.

- **Faster engine startup:** the dynamic libgodot work reduces overhead in the
  engine-loading path, making project/editor startup more responsive.

- **Expanded Learning Center content:** Marco’s samples and the Terrain3D demo
  are now available, with the new material added across supported localizations.

- **Improved secure networking:** domain-token-based TLS support is now
  integrated into the Godot/Swift bridge.

- **Duo support:** since we share a codebase with iOS, this release restructured
  some internals to support the Duo, it should not have an impact, but that is a
  big internal change.

### Bug fixes

- **Run Scene no longer keeps a stale selection:** when the selected scene file disappears, the editor clears that selection instead of trying to launch a missing file.

## Build 2349

## Improvements

- Coding Assistant: we are leveraging PiSwift's new CodeMode which reduces
  extensively the need to approve external tools like Bash did in the past.
  
  You can direct the built-in assistant to use bash if you prefer.

- Coding Assistant now has a new "Allow Edits" mode, similar to Claude's system
  intended to reduce the number of approvals that edit your project, laxer than
  Ask, stricter than allow everything.

- Our updater will now work for folks that chose to install Xogot in a
  non-standard location and will now update that version in place.

## Bug Fixes

- Fixed Xogot failing to work after an unsuccessful deployment, if you canceled
  an operation midway to a deployment to iOS, and then tried to run locally, the
  local process would not launch.

- Fixed SDK framework loading in Swift compiler macros.

## Build 2342

### Improvements

- Improved macOS Swift build reliability by ensuring SwiftPM build tools can
  locate SwiftGodot frameworks before staging, while removing the temporary SDK
  search path from the staged game library.

- Updated the bundled SwiftGodot component to v0.99.1.

### Bug fixes

- Fixed a crash when reloading Swift code after returning to the editor by
  refreshing stale singleton bindings.

- Fixed wireless device launches losing the Godot debugger before the game
  started; GDScript breakpoints, game output, and cleanup now work correctly.
  #3386


## Build 2337

### Improvements

- Agent: we now allowSupport editing existing custom provider accounts, 
  including credentials, endpoints, dialects, model limits, and model lists
  while preserving the provider identity and existing model settings.

- Inspector: added support for metadata editing in objects.

- Modeler: Improve the bezier experience for editing, you can now "lock" the
  bezier point while editing to allow you to move it across certain axis
  (helpful to raise your bezier mesh for example),

### Bug fixes

- Fix a scenario that would trigger unreliable Swift builds.

- Fix libgodot startup-failure cleanup in multi-instance builds, including
  proper release of engine resources and failed-instance memory. (Crash#36)

- Fix Swift build product lookup after successful builds when products are 
  located outside the previously searched build-tree paths.

## Build 2326

### Improvements

- Added editable Skeleton3D Bone Map controls to Advanced Import Settings,
  including profile, group, humanoid bone mapping, and automatic mapping.

- Improved import progress reporting by counting meshes dynamically and scaling
  progress totals to match the actual workload. (#2883)

- Synchronized Deployment Settings with the selected runnable Godot export
  preset - two common locations now edit both places - and this also fixes the
  missing version number which triggered errors from GameCenter.   

- Improved macOS export reliability by waiting for active project scans and
  imports to finish before exporting, with better texture preflight,
  cancellation, diagnostics, and test coverage.

- Upgraded the AI integration to PiSwift 1.0.4 and its built-in MCP provider,
  improving MCP tool permissions, server lifecycle handling, sign-in flows,
  nested tool display, and slash commands. (#3333). 

### Bug fixes

- Fixes missing version number when deploying to iOS devices

- Fixed macOS imports showing the wrong property editor when editing
  resource-typed import options.

- Fixed the Bone Map inspector layout so the silhouette and pickers remain
  stable without reflowing.

- Fixed export failures caused by starting an in-process PCK export while the
  project filesystem was still being scanned.

- Fixed cleanup of older macOS candidate assets to prevent storage exhaustion.

## Build 2318

### Coding Assistant Improvements

- You can now open the coding assistant on a dedicated window.  You can
  configure this as a setting to be the default, or you can use the hotkey
  command-shift-0 to open the window, or click the window icon on the AI tab.

- The composer now can include context for various elements in your project and
  attach various assets.

- The composer now can complete project files, scene notes, settings and other
  bits.

- Routine errors no longer look like panic situations, they are rendered mildly
  like any other transient operation.

### Improvements

- Small improvements to the convert-to-swift-package process introduced in the
  last release.

- Improved `xo ui build` to accept bare JSON numbers and booleans in properties and report detailed validation paths.

- Improved scene import progress reporting to show the actual import stages
  instead of a hardcoded 104-step count. #2883

### Bug fixes

- Fixed double-clicking a scene not loading it and reinitialized RID caches.

- Fixed scene reloading behavior.

- Fixed hot reload leaving freed Swift classes registered in ClassDB, which
  could crash during subsequent reload processing. #3379

## Build 2307

### Improvements

- Swift package migration is more robust: it validates source names, preserves
  open tabs and breakpoints when files move, updates references safely, handles
  errors per file, and improves new-script placement and attach-script paths.

- Bezier drawing in the modeler is no longer experimental.

### Bug fixes

- Keep open scenes synchronized after creating a Swift package, avoiding
  repeated external-change warnings.

- Preserve literal debugger variable-name suffixes and stable debugger paths
  when uniquing duplicate names.

- Prevent startup cleanup from calling back into Xogot after startup failure,
  fixing #3350; startup errors are now logged for diagnosis.

## Build 2299

### Improvements

- Apple Exports: Improved export preset parsing and management for Apple
  platforms, this fixes several problems in the deployment capabilities tab

- Mac Export: Added support for signing with non-exportable signing keys for Mac

- Updated the Learning Center for Godot 4.7 with refreshed samples, tutorials,
  videos, and featured content.

- Fixed the native debugger occasionally leaving device games paused after
  attaching by waiting for the attach stop before completing configuration.

- Fixed embedded macOS games missing the initial mouse-enter and focus events
  when starting in the Game tab. #3229

- Fixed macOS project configuration and entitlements for supported simulator and
  Mac builds.

## Build 2291

### Improvements

- Added a redesigned macOS file picker with an open-panel toolbar, favorites and
  recents sidebar, sortable table and icon views, and grouping. (#3251)

- Added modeler bevel support to the coding agent.

- Modeler operations now show up on the Inspector if it is open and vanish from
  the scene, or go into the scene if you close the inspector.

- Split the component page into two pages.

- Added support for external agents including opencode and hermes.

- Made Godot keyboard shortcuts work regardless of GridMap editor focus.

### Bug fixes

- Fixed GridMap meshes being rebuilt continuously, should be a lot faster to
  scroll and pan when you have a GridMap selected.
  
- Fixed missing registrations that caused the `helo` warning.

- Fixed large AI file writes hanging.

## Build 2278

### Improvements

- Added Linux export support for non-x86 architectures.

### Coding Assistatnt

- Improved `xo` editor screenshots and viewport handling.

- Added automatic screenshot source selection based on the selected node or
  scene contents, including 2D scenes while the editor is in another mode.

- Added mode information to screenshot output.

- Added node-path targets and `--no-collision` to `xo modeler create` (for
  example, `xo modeler create /Wall --type cube`), while keeping the original
  syntax.

- Improved Modeler state output with concise quiet-mode summaries, including
  batch JSON output.

### Bug fixes

- Fixed deployment when a platform has one export preset: it is selected and
  saved automatically before deployment (#3327).

- Deployment errors caused by invalid Apple export settings now offer a way to
  open Export Presets. The destination menu refreshes when the sheet closes
  (#3327).

## Build 2267

### Modeler

 - New: added Bevel Mode, with live topology previews, adjustable
   amount/profile/segments/clamping/normal handling, validation, undo/redo
   support.   Activate with Command-B / Command-Shift-B shortcuts.
 
- Added Blender-style instant transforms for move, rotate, and scale, including
  axis/plane locks and numeric input via `G`.   Then you can use X/Y/Z or
  Shift-X/Y/Z to lock the movement to a direction/plane

- Improved Modeler collider refresh after mesh edits without replacing scene
  nodes or changing ownership/order.

- Improved remote-edit safeguards so edits cannot modify transient Modeler
  previews, and instanced-scene child/override edits are rejected when they
  would be discarded.

### Improvements

- Improved `xo eval` with timeouts, awaited calls, multiline dictionaries, and
  clearer parse errors.

- Embedded macOS games continue rendering while the editor is inactive.

- Added RevenueCat App User ID migration for signed-in users. #3290

- Favorites handling now compares normalized file paths, avoiding duplicate 
favorites when node identifiers differ.

### Bug fixes

- Prevented heavy CPU consumption when a missing dynamic library is queued for
  loading or unloading.

- Fixed game crashes when running projects on iOS.

- Fixed edited Modeler colliders not being refreshed in the physics space.

- Improved GDScript evaluation compile-error diagnostics, including captured
  compiler output and numbered wrapped source.


## Build 2260

### Improvements

- Open shared settings directly from the project launcher, including
  application-level AI, account, runtime, and MCP settings.

- Improve `xo` game workflows with clearer coordinate help, reliable game-start
  waiting, richer game-control output, and better diagnostics for scripts,
  breakpoints, and captured output.

- Improve `xo` scene and modeler workflows: support real-world modeler use
  cases, align command-line arguments, fit 2D/3D collision shapes from visual
  bounds, report skipped sources, and respect `.gdignore` directories.

- Improve batch command output with structured JSON for validation failures and
  more complete rollback/status information.

- Improve Xogot agent guidance and skill routing, including safer workflows for
  scene edits, stale instances, scripts, autoloads, screenshots, and runtime
  checks.

- Split the agent skill bundle into focused references and improve its macOS
  tooling documentation.

- Make editor tabs fully clickable across supported platforms, preserve
  transient-tab promotion on double-click, and avoid automatically selecting
  another tab when one is closed.

- Add macOS text-field prompts that explain where users should paste code.

### Bug Fixes

- Fix a stale Control pointer in the editor’s offset-transform preview that
  could be used after the node was freed. (#3319)


- Fix modeler command handling and remote-control behavior exposed by real-world
  use, including scene-save timing, scene-path handling, property 
validation, shape-bound calculations, and game-instance selection.

- Fix `xo` batch validation failures so JSON output has the same complete result
  shape as successful batches.

- Fix reported game-control centers and clarify that mouse coordinates are
  relative to the game window.

- Improve errors when a game exits, stops at a breakpoint, or fails to become
  live during `xo project run`.

## Build 2252

### Improvements

- Improved Modeler tool state handling and test diagnostics, including safer
  scene and selection tracking across embedded editor instances.

### Bug Fixes

- Fixed a crash during documentation generation when an inherited property has
  no matching ancestor (#3318).

- Prevented duplicate SwiftGodot type registration, addressing a reported crash.

- Fixed Modeler tools being incorrectly cancelled when bridge wrappers
  represented the same Godot object, and ensured tools are cancelled safely when
  their editing node is removed or the selection changes.

- Prevented pending resource renderers from colliding when multiple embedded
  editors are active.

- Embedded Godot callables are now initialized correctly, making registered
  callable methods available to the embedded editor.

## Build 2242

- Fixes a crash when the agents stop the editor.

## Build 2239

- Improved direct-signing reliability by preserving `CFBundleSupportedPlatforms`
  metadata, rebuilding affected cached bundles automatically, and reporting
  clearer errors.


- Added further AppSigner diagnostics.

- Improved Modeler HUD defaults on iOS.

- Updated PiSwift and SwiftUI integration, including a fix for Claude Opus 5.5
  not working.

- Restored the build configuration for affected Godot components.

## Build 2236

- Added functional **View** and **Gizmos** toggles to the 2D editor toolbar.
- Fixed the TileMap editor so its grid clears when the layer is deselected.
- Fixed a news-carousel selection crash.
- Added configurable local development signing backends.
- Improved localization for the new signing configuration.
- Restricted MCP imports from other tools to macOS, where the feature is
  supported.


## Build 2230

- Expanded AppSigner diagnostics.

- Added raw bundle-export testing without logging key material.

- Added Apple certificate checks and local fingerprint comparisons to make
  signing failures easier to diagnose.


## Build 2228

- Added additional AppSigner diagnostics to identify keychain-lock and signing failures.

## Build 2226

### Improvements

Modeler: user interface improvements.

iOS: Export to this platform now has a fast path

iOS: diagnostics for signing

## Build 2222

### Improvements

- Code Assistant: import MCP servers from Codex and Claude configurations, with
  selection controls and clear handling of unsupported or duplicate servers.

- Modeler: improve inset editing, material assignment, selection behavior,
  polygon creation, construction-frame placement, and default grid/checker
  materials. New shapes share a project-local Grid material instead of embedding
  duplicate textures.

### Bug fixes

- Modeler: fix polygon extrusion direction, UV placement after frame transforms,
  vertex-selection mode inference, and inset rim generation.

- Fix Metal rendering issues involving sampler stage masks and shader reflection
  across stages.

- Fix Jolt and physics-interpolation reinitialization when the engine is
  reinitialized.

- Fix built-in resource destruction after stopping an engine instance.

- Fixed iOS export validation and export to use the template selected by the
  user instead of always choosing the Mono template.

- Improved iOS deployment diagnostics and add some recovery guidance.


## Build 2215

### Improvements

- Modeler is now enabled by default and has a few new features: face insets,
  soft selection, oriented-poly shape creation, persisten mesh element IDs,
  stale-revision protection and scene extraction.

- Added support for managing Android Gradle templates from the export workflow
  and `xo`, including status, installation, upgrades, prerelease templates, and
  conflict reporting (#3283).

- “Export Game” from the menu now triggers the Export Game Option, and
  introduced a dedicated "Export Game to games.xogot.com" optjon

- Coding Assistant: Added `/review` and `/end-review` commands to the coding
  assistant, with improved review-session state, questions, folder selection,
  cancellation, and extension notices (#3068).

- The editor command palette now includes global commands when opened from the
  editor.


### Bug fixes

- Fixed Modeler mesh sharing for nodes inside scene instances, avoiding unwanted
  private mesh copies and preserving correct save/undo behavior.

- Fixed `xo` inline evaluation to return expression values and support inline,
  block, and complete `EditorScript` forms.

- Fixed targeted screenshots to honor camera elevation, azimuth, and field of
  view, wait for the updated frame, and restore the editor camera.

- Fixed cinematic capture producing a black frame by rendering the shared 3D
  world.

- Made Swift debugger navigation ignore symbol names and other locations that
  are not readable Swift source files, avoiding invalid resource loads.

## Build 2203

### Improvements

- Added experimental **Bezier Plane** modeling with flat strips, improved
  tangent editing, plane-constrained dragging, clearer handle selection, and
  width controls.

- Added experimental **Bezier Block** modeling, including extrusion height
  editing by touch, pointer, or Options controls, plus editable height in saved
  recipes.

- Added MCP server support to the coding assistant, including configuration and
  management from AI settings, Keychain-backed bearer tokens, platform
  filtering, and improved MCP runtime lifecycle. (#3095)

- Added keyboard shortcut hints to the modeler viewport context menu.

- Synchronized the native editor and Godot editor when the bottom panel is
  closed.

### Bug Fixes

- Fixed a shutdown crash caused by deferred editor selection callbacks during
  Godot teardown. (#3262)

- Fixed a regression where clearing the remote debugger inspector could access
  editor docks after they had started exiting. (#3264)

- Fixed embedded game screenshot support by replacing dynamic method invocation
  and stale cached method bindings with SwiftGodot APIs. (#3272)

- Avoided repeated resource-type traversal when determining allowed types.
  (#3277)


## Build 2186

Fixes the upgrade path from Xogot 4.6 to 4.7

## Build 2183

Intermediate build to fix the upgrade paths  from 4.6 to 4.7

## Build 2180

### Improvements

- Modeler: Performance improvements during mesh editing and drag operations.

- Modeler: now snap is consistent across gizmos.

- Coding Assistant: it will now for downloading the latest AI model catalog from
  pi.dev, so newly released models become available without an app update
  (#3212).


### Bug Fixes

- The macOS file picker back and forward buttons now work (#3250).

- The Asset Store search field’s clear now works (#3249).

- Fixed the on-screen keyboard not appearing for multiline text fields and code
  editors (#3255).

- Fixed stale mouse focus after opening an exclusive child window, which could
  break VisualShader node dragging and shader toolbar interactions.

## Build 2172

### Improvements

- Modeler: Improved modeler vertex handles with clearer, circular rendering and
  better visibility.

- Modeler: Improved modeler toolbar placement so it remains accessible above the
  bottom panel and avoids viewport occlusion.

- Modeler: Remember the last tab opened in the paint window.

### Bug Fixes

- Fixed a macOS hang when opening Project Settings.

- Fixed Command-A incorrectly invoking add-child while a sheet is presented.

- Prevented conflicts between Xogot’s commands and built-in Godot editor
  shortcuts.

- Modeler: Fixed gizmo selection tracking when node instances are recreated.

- Modeler: Fixed cylinder cap geometry by using center triangle fans.

## Build 2162

### Improvements

- Added remote Modeler editing, editor-history commands, and expanded Modeler
  workflows through the `xo` commands.

- Improved Modeler UV editing, including UV-orientation preservation and clearer feedback for unavailable actions.

- Added Modeler pivot controls that preserve world geometry and child placement
  while supporting center, first-vertex, and custom pivots.

### Bug fixes

- Fixed Modeler loop and ring selection being swapped on quad meshes.

- Fixed Modeler palette reliability issues that could leave the palette unusable.

- Fixed Modeler project-path handling and improved remote workflow path
  handling.

- Fixed focus handling when opening a native exclusive child window.

## Build 2154

### New: Xogot Modeler.   

The Xogot Modeler lets you build and edit 3D levels directly in Xogot.
  
Start with ready-made shapes like boxes, cylinder, spheres, stairs, or draw your
own shapes and then edit vertices, edges, and faces to shape them into your
needs.    You can then add materials, colors, UV maps, smoothing, and collision.
Go from a quick level layout to an exported game mesh in one workflow.

Some of the features supported:

  - Select, move, rotate, and scale vertices, edges, faces, or complete objects.

  - Extrude, bevel, subdivide, weld, collapse, cut, fill, offset, and
    triangulate geometry.
  
  - Merge, mirror, duplicate, detach, freeze, and change object pivots.

  - Assign materials and vertex colors, control smoothing, and edit normals.

  - Project and edit UVs, generate lightmap UVs, and create collision shapes.

  - Combine meshes with Boolean operations such as union, intersection, and subtraction.

  - Export meshes as OBJ, STL, PLY, Godot Mesh, or GLB files.

The Mesh UV editor lets you map textures without leaving Xogot

### Improvements

- Improved 3D navigation to match upstream Godot, including modifier-based
  pan/zoom/orbit behavior, navigation presets, mouse buttons, and modifier
  synchronization. (#3175)

- Gemini authentication now uses API keys instead of the unsupported Gemini CLI
  OAuth flow.

- New mesh creation defaults to a 20-sided cylinder.

- Automation: the "xo" command can now be used to transfer screenshots from
  remote devices over the debugger connection (#3209).

### Bug fixes

- Fixed positional key bindings on macOS with non-QWERTY keyboard layouts in the
  embedded Game Tab. (#3244)

- Fixed crashes when handling zero-initialized NIL Variants from extensions that
  were created without an attached Godot instance.

- Fixed Android exports passing `--scene` to stock Godot templates, which do not
  support that option, same limitation as Web Exports. (#3245)

## Build 2126

Users will now be offered to upgrade their Xogot 4.6 editors to 4.7, keeping
both editors active (4.6 is renamed).   Not strictly necessary, but a rehearsal
for future updates - we think that we will be shipping multiple side-by-side
editors as it is a common industry practice.

### Improvements

- Console: we are experimenting with having  `SwiftTerm` as an optional output
  backend.

- Expanded `xo` automation capabilities to close a Godot AI gap `#3211`, including large Xo command and XPC API surface increases for workflows, classes, files, resources, grids/maps/input maps, and game automation.
- Broadened export/debug support for Android/Web and added export-log reporting in the Report Navigator.
- Improved editor workflow/UX and tooling polish:
  - Removed empty inspector nav bar above filter field.
  - Added in-game camera override support and cleaned up redundant gesture/camera manipulation settings.
  - Better deployment/run destination and web template policy plumbing.

## Bug Fixes
- Fixed several 4.7 merge regressions in editor tools and 3D navigation:
  - `Surface the Godot 4.7 Follow Selection on all platforms` — restores behavior for `#2759`.
  - `Surface the Godot 4.7 Path3D Snap to Colliders option in the Xogot toolbar` — restores `#2739`.
  - `Restore the 4.7 vertex-snap mouse-motion handler` — restores `#2756`.
  - `Surface the Godot 4.7 3D ruler tool with a Show Components toggle` — restores `#2758`.
  - `Surface the Godot 4.7 trackball rotation toggle` — restores `#2879`.
  - `Fix #3213: restore Xogot trackpad navigation on macOS for 4.7` — restores `#3213`.
- Fixed inspector embedded-controls rendering regressions in 4.7.
- Fixed debugger type-name display path to show Godot 4.7 type names instead of `ObjectID`.
- Addressed Android/Web export correctness issues.
- Resolved 4.7 build regressions (coverage/build argument and related plumbing issues).
## Build 2097

### Improvements

Continued updates to our export story, and polishing it across the board, one of
the new features is that we now added Web export support, along with debugging
capabilities.   

We have also added preliminary Android support.

- Added a dedicated tab for export logs in the Report Navigator and routed
  command output into progress reporting.

### Bug Fixes

- Fixed macOS native file dialogs for embedded display server modes, resolving
  issues with `file_dialog_show` and `use_native_dialog` on macOS; fixes #3234,
  #542.

- Fixed export output validation so PCK/ZIP/patch exports skip platform
  runtime-template validation when appropriate.

- Fixed signal connection and code-drop regressions in the scene workflow (issue
  #3217).

- Fixed export reporting and log wiring issues that required a separate report
  tab and more stable progress updates; this also resolves #3230.


## Build 2075 (4.6), 2077 (4.7)

### Game Exporting

The major theme for this release is that we are bringing the "Export" window to
Xogot on Mac.  This allows you to manage all the capabilities like encryption,
script-export, patching to your project, and you can now export your project to
Android, Web, Linux and Windows - but we blended all of our helper tools to
continue to help you with Apple development - like you would in Xcode.

We have also folded support for debug/release
builds in this version.   

Release builds are notorious in that they have smaller
payloads but they can not be debugged.

Currently, only the Apple-based templates are runnable, that is, those are the
only ones that show up on the target menu and the only ones we can debug and
run, but we are working on both Web and Android support now.

Our exporting templates use the published Godot templates.

The entire Export functionality is also available to AI agents via "xo"

### Improvements

- Added full multi-selection support in Groups inspector so GroupPad checks/edit state correctly across selected nodes and group operations are applied consistently.

- Added major MeshLibrary authoring support by porting the Godot MeshLibrary
  editor into Xogot with GridMap integration and live inspector-backed resource
  editing. (#2741)

- When you open a project with a different Godot version, we can now offer to
  launch the other version of Godot for you.

- Added clearer version-mismatch UI/behavior so relaunching stays on running
  version by default and relaunch targets are labeled with versions.

- Added version-aware Godot 4.7 support improvements in the debugger/property
  inspector layer (object type naming and related compatibility checks). (#2738,
  #2896)

### Bug fixes

- Fixed auto-detection so a removed Swift codebase no longer forces Swift
  compilation in editor startup flows.

- Fixed generated-export detection (`dummy.swift`) to avoid incorrectly
  triggering the Swift plugin selector.

- Fixed Autoload dialog behavior and validation edge cases (duplicate entries,
  scene-name validation, and legacy root-save flow); fixed related lifecycle 
  issues so the dialog no longer leaves dead state. (#2750)

- Fixed MeshLibrary drill-down behavior that could collapse the bottom panel.

- Fixed drag-and-drop material/node preview cleanup and reset behavior to avoid
  stranded preview materials/nodes.

- Fixed hidden-script-editor cursor/interaction glitches by hiding the
  code-editor web view from hit-testing when it is off-screen.

- Fixed region-editor resize handles shrinking at high zoom levels.

- Fixes localization for Chinese and Portuguese #3224.

- Fixed Xogot remote version handoff launch handling that could leave projects
  routed incorrectly when target app was already running.

- Fixed autoload deletion in macOS Project Settings when names and IDs were
  getting mismatched.

- Fixed export preset hash caching so preset/credentials changes invalidate
  deployment bundles instead of reusing stale artifacts.

## Build 2037

### Improvements

- Added C# language availability UX improvements: the script picker now clearly
  marks unavailable languages, and project parsing now checks `[xogot]` markers
  for both Swift and C# language support.

- Added C# flow in editor for opt-in activation (project action +
  restart/install marker handling).

### Bug Fixes

- Fixed blank inspector state after closing a scene tab by restoring the
  previously selected inspector page instead of leaving `.noneSelected`.

- Fixed Scene Tree clicks on newly expanded children that previously resolved to
  no selection and emptied the inspector (#2409).

- Fixed inspector value updates when the same Godot object was re-wrapped with a new store by comparing providers by identity instead of object handle.

- Fixed the C# activation path and related UI flow so projects can properly
  show/enable the C# option when supported, addressing #3214.

## Build 2033 (Aug 14th, 2026)

### Improvements

- Added Godot 4.7 Pilot Camera support across platforms. (#2761)
- Added an “Other” root-node option to the New Scene dialog, allowing scenes to be created with any node type. (#3196)
- Redesigned agent-run presentation with compact work regions, clearer transcript grouping, expandable tool activity, timing, usage summaries, and improved incremental rendering. (#3204)
- Updated the Marker3D icon to match Marker2D.

### Bug fixes

- Fixed embedded Godot frame delays blocking the macOS run loop, which could stall remote-control and agent requests for up to several minutes in backgrounded editors.
- Fixed Swift package completion for vanilla packages by excluding generated runtime sources from scanning and `.swift.uid` sidecars from SwiftPM targets; improved component-install completion handling.
- Fixed a crash encountered during testing.

## Build 2023 (Aug 13th, 2026)

### Improvements

- Added embedded game screenshots to XO/Agent remote capture.

- Improved editor UI performance and responsiveness during heavy
  transcript/tool-result rendering.

- Added the Godot 4.7 trackball rotation toggle (#2879).

### Bug Fixes

- Fixed Godot 4.7 Follow Selection so it works from the toolbar and keyboard
  shortcut, with a native follow-mode control in the viewport (#2759).

- Fixed a project-close crash in both Godot engine variants caused by
  double-freeing an extension method binding.

- Fixed Mac deployment signing by resolving to the corrected zsign version.

## Build 2015 (Aug 11th, 2026)

### Improvements

- Added a **Versions** window for managing installed Xogot release lines, update
  channels, upgrades, downgrades, and separate installations.   This will come
  in handy when we release 4.7 in parallel

- Added `xo` default-application management and improved `xo doctor` diagnostics
  for app and broker configuration.

- Added a GraphEdit minimap, direct minimap navigation, and Magic Trackpad
  panning.

- Improved component downloads with progress during verification, cancellation
  during extraction, cleanup of partial files, and recovery after failed
  installs. #3190

- Added the ability to delete AI conversation folders; their conversations are
  returned to the main Conversations list.

- Improved AnimationTree breadcrumbs by showing the actual node type.

- Added contextual help for TileSet editor properties.

- Kept the macOS editor responsive to `xo` remote-control requests while it is
  in the background.

- Improved asset-store compatibility by using the running engine version when
  checking assets.

### Bug Fixes

- Fixed adding AnimationTree states for animations in named libraries. #3191

- Fixed a TileSet inspector crash when hovering property rows.

- Fixed undo after deleting a TileSet Scene Collection entry.

- Fixed stale text in the macOS multiline property editor after undo or redo.
  #3199

- Fixed selecting a path when creating a shader, including loading an existing
  shader. #3197

- Fixed Scene tree visibility indicators failing to update when switching
  TabContainer tabs. #3198

- Fixed an editor dependency compatibility issue. #3201

## Build 1984 (Aug 7th, 2026)

### Improvements

- Improved iOS device deployment from the macOS editor: PCK exports now run in a
  separate process, keeping the editor responsive, showing packing progress, and
  allowing the operation to be stopped.

- Improved Chat performance and reliability for long conversations, with
  smoother scrolling, more reliable rendering of large responses.   
  
- Chat interface: force the width to be the same as the input box, looks better

- New AnimationTree editor support: we have been working on this for a while, a
  replacement for the Godot one - and finally closed all the gaps - would love
  to hear your feedback.  We think we improved upon many of the core UI elements.

### Bug Fixes

 - Prevented crashes when opening a .NET project on installations without .NET
   support.

- Fixed cross-file Rename Symbol for Swift and GDScript, including reliable
  saving and language-server updates after renames. #3136

- Fixed AnimationPlayer playback when animations or animation libraries are
  removed, replaced, or renamed during playback. #3164

- Fixed cancelled deployments that could leave the editor unable to deploy again
  or leave Console Output appearing to run indefinitely.

## Build 1978 (Aug 5th, 2026)

### Improvements

- Added `xo component` commands to list, install, and remove language support
  and export templates without starting Xogot.

- `xo project run` now reports missing language support, the .NET 8 SDK, or
  export templates in a structured format, including installation guidance for
  automation.

- Running swift projects repeatedly will no longer ask for permission to access
  your folders, only the first time (we now make sure we have a stable bundle ID
  for Apple's TCC)

- Improved .NET deployment feedback with live publishing status and output, plus
  persistent publish logs in deployment reports.

### Bug Fixes

- Fixed native debugger communication failures that could leave Pause
  unavailable; debugger disconnects and pause, continue, and step failures are
  now reported clearly.

- Fixed breakpoint changes made while the native debugger was attaching being
  lost.

- Fixed Swift debugger startup stalls from holding the game indefinitely; the
  game now starts if attachment exceeds the timeout.

- Fixed .NET deployment performing an unnecessary second synchronous build
  before launch, which could freeze the editor or run an outdated assembly after
  a failed deployment.

- Fixed .NET pack and ZIP exports unnecessarily publishing managed output that
  is not embedded.

- Fixed an editor icon fallback recursion caused by an empty class name.

- Fixed camera override manipulation.

- Fixed Git panel content not expanding to fill its tab.

## Build 1971 (Aug 4th, 2026)

### Improvements

- Added support for device deployment of .NET code: we are extending our .NET
  support from just the "Local Editor" configuration to the packaged versions
  for Mac and iOS systems using Native AOT.   Contains publish, deployment and
  debugging of C# projects via LLDB, like our Swift support does

- There are some known gaps: currently the publish stage is using the existing
  Godot infrastructure which builds much more than it should, and is a blocking
  operation (so Xogot goes unresponsive while building).   This will be fixed in
  an upcoming release.

- For the native AOT .NET debugger, we roll out a different way of rendering
  debug variables - as we can not rely on the traditional .NET debugger.   and
  we improved the debugger variable display, including more readable C# type
  names and values for strings, arrays, lists, null references, Godot strings,
  and packed arrays.

### Bug fixes

- Fixed incorrect colors in the Inspector when using Dark Mode. #3165

- Fixed Physics Layer changes not being applied to tiles.

- Fixed a crash caused by recursive `_set_impl` calls.

- Improved deployed-game debugger teardown and attachment handling to prevent
  stale debugger processes from interfering with later launches.


## Build 1966 (Aug 4th, 2026)

### Improvements

- Made local Swift debugging substantially more reliable, including support for
  preparing a debuggable local app runner when needed.

- The debugger REPL’s `b <file>:<line>` command now creates persistent editor
  breakpoints, with gutter indicators and navigator entries.

- Expanded the Swift debugger REPL to support the full LLDB command surface.
  #3096

- Added rich BBCode rendering and tappable source locations for engine
  diagnostics in the output console.

- Improved Coding Assistant support for Google API-key configuration.

### Bug fixes

- Fixed SwiftUI toolbar crashes caused by background rendering. #3161

- Fixed a shutdown crash caused by Godot lifetime ordering. #999, #512

- Fixed GDScript breakpoints failing to surface the debugger after a Swift debug stop.

- Fixed double-clicking an Asset Browser item not opening its import view. #2920

- Fixed a BBCode parser crash at the end of input. #3157

- Fixed the AnimationTree panel not appearing. #3158

- Fixed single-click selection in Find. #3138

- Fixed project icons using the wrong aspect-ratio mode. #3141

- Fixed a Reorderable Tab Bar crash during SwiftUI background rendering.

## Build 1945 (Aug 3rd, 2026) 

### Improvements
   
- The Coding Assistant now uses Command-0 as its keyboard shortcut, matching
  Xcode.  

 - The Coding Assistant now receives project-specific Swift build guidance,
   including the exact build command and clear instructions when Swift Support
   must be installed or a build must be run from  Xogot 

 ### Bug Fixes 

 - Improved Coding Assistant error presentation and moved model configuration
   into a dismissible sheet, so the configuration screen is no longer
   inescapable. #3116
 
## Build 1942 (August 2nd, 2026)

### Improvements

- Added Go to Definition for Swift and SwiftGodot symbols in the macOS code
  editor. #3137

- Added detailed, live Swift build progress, including the current build phase,
  active item, and completed-unit counts. #3146

- Expanded `xo` editor automation with scene state, unsaved scene creation,
  undo/redo information, and direct editor-output access.

- Added a context menu when right-clicking empty space in the FileSystem
  browser. #2633

- Prevented Swift-based scenes from losing their Swift classes during Clean and
  Build operations, with safeguards for unsaved work and undo history.   This
  covers plenty of scenarios, and I really would like to get some feedback on
  whether the prompts are acceptable on clean/reload.

- UI Improvements: Kept Scene tree row controls and Debugger variable values
  visible instead of allowing them to scroll out of view. #3147.   And now we
  always dock those icons on the right.

### Bug Fixes

- Fixed a crash while formatting profiler monitor values. #3153

## Build 1920 (July 31st, 2026)

### Improvements

Swift support gets a number of new features:

- Hot reloading for your Swift-based tools

- Added Swift build and deployment support for Mac, iPhone, iPad, and Apple
  simulators, including native libraries.

- Added Swift debugging for apps that run on Mac, in the iOS Simulator, and on
  connected iOS devices.

- Improved Swift project setup with an option to create a Swift package after
  the first Swift script and an always-available Create Swift Package command.

Made the C# pipeline more resilient and also fixed:

- .NET builds that could remain in progress and block later build or play actions.

- C# scripts that failed to load when a project ran in a separate Mac game window.

### Bug Fixes

- Fixed the Root Type class picker in Advanced Import Settings and restored the correct picker appearance. #3058

- Fixed the SpriteFrames editor so that it opens for a SpriteFrames resource inside a custom resource.

- Fixed missing main-screen and toolbar buttons in editor plug-ins, and fixed
  pop-up menus that did not respond. #3122

- Fixed code editor shortcuts so that Shift-Command-Comma opens Project Settings
  and Command-Shift-K cleans the project instead of deleting a line. #3133,
  #3118

## Build 1901 (July 29th, 2026)

### Improvements

- Swift projects now use the public SwiftGodot SDK. This supports standard Swift
  packages and compatible newer Xcode versions and addresses the previous
  brittle support.

- Swift games rebuild after Swift SDK updates. This keeps their runtime files
  current.

- Xogot detects Swift class-name conflicts before it builds a project. This
  helps prevent editor exits.

- C# projects now wait for Godot to finish builds and assembly reloads before
  they start.


### Bug fixes

- Fixed C# tools that could stay unavailable when they started after the editor.
- Fixed C# build status that could complete too early or fail from a timeout.
- Fixed an editor crash caused by excess deferred socket operations.
- Fixed the macOS .NET build integration.

## Build 1895 (July 28th, 2026)

### Improvements

- Xogot now checks the C# component and .NET runtime before it opens a C#
  project. If setup fails, Xogot gives clear guidance and can copy diagnostic
  details for Xogot Support.

### Bug fixes

- Fixed a startup race that could prevent a C# project from finding the .NET
  runtime.

- Fixed macOS app signing for .NET JIT compilation, which C# project support
  requires.

- Fixed Swift Godot method calls that return small integer values. These calls
  could corrupt memory and crash optimized builds.

## Build 1888 (July 28th, 2026) 

### Improvements

- Enabled C# and Swift project support by default on macOS.

- Improved Git history and the source-control inspector: branch and tag names
  now wrap, and extra references show an overflow indicator.

- Improved the scene picker so it lists only supported scene file types. #3110

### Bug fixes

- Fixed Go to Definition across files and built-in class documentation in the
  code editor. #3087

- Fixed bottom spacing in Issue Navigator results. #3115

- Fixed Find panel selection, replacement, result order, and search-history
  behavior.

- Fixed C# project launch: Xogot now gives clear guidance when .NET support is
  off and starts .NET only for C# projects.

## Build 1881 (July 27th, 2026)

### Improvements

#### .NET and Swift

.NET and Swift come to Xogot.   You can now bring .NET projects, and we have
bundled quite a nice experience - we have editor code completion, integrated
debugging with both and we wired this up to our LSP-capable editor so plenty of
capabilities that you have come to expect from tools like Visual Studio are just
supported out of the box by both of them.

For Swift, you can create "naked" scripts, just like GDScript, or you can
include a proper Swift Package to organize your code from the start (we offer a
menu option to prime your Swift project),

There are hundreds of small touch-ups in this language integration experience,
that we think will make your experience very pleasant.

This is the first step in our journey to provide the full stack support, but we
are incredibly pleased of where we are starting from - and would love nothing
more than to get your feedback on which features we should prioritize to put a
bow on the feature.

#### Git

Added multi-repository Git pull and push dialogs for projects with submodules,
including per-repository rebasing, push destinations, force-with-lease, tag
selection, batch operations, and retry support.

#### Other Improvements

The new Swift and .NET support made us reconsider the needs for tab management
(as you often single-step or step into functions in files that you are editing).
So we added transient and pinned editor tabs.

Added full file paths to code and scene tab tooltips on Mac. #2876

- Added direct keyboard, mouse, and gamepad input recording to Input Map
  settings on Mac #2986

- Added a GDExtensions page to Project Settings with compatibility details,
  reload controls, and links to extension files. (a 4.7 feature  coming early #2746

- Coding Assistant gets a new composer: what we had was ok for a first
  prototype, but I am taking inspiration from the UI in other agents and
  adjusting the style (centered pill).   It also has a much simpler model
  picker.

- Coding Assistant Inspector got bulk operations for managing conversations
  (#3050).

- Added expanded AI settings for conversation behavior, images, skills, advanced
  controls, and response display. #3081

- Added a clearer full-access confirmation sheet that explains the capabilities
  being requested. #3071

- Improved live-output scrolling with reliable follow-to-bottom behavior on both
  the coding assistant and the Debugger REPL.
  
- Debugger REPL: persistent debugger command history, and repeat-last-command
  support - for that LLDB/GDB experience that every iOS user is craving #3097,
  #3100

- Improved debugger workflow by bringing the editor forward at breakpoints,
  returning the running game to the foreground on resume, and recycling
  debugger-opened files into a dedicated transient tab.

- Made the editor output-line limit apply consistently on launch and remain
  synchronized with the editor log.

### Bug fixes

- Fixed a rare editor-settings crash caused by excessive SwiftUI view copies
  exhausting background-thread stack space. #3108

- Fixed a crash when closing or switching away from an invalidated Skeleton3D
  inspector. #3070

- Fixed the SpriteFrames editor integration so the correct editor appears
  reliably in the bottom panel. #2502

- Fixed failed or cancelled game exports being reported as successful. #3072

- Fixed the code tab bar collapsing or disappearing while tabs were still open.

- Fixed tab-closing shortcuts on Mac: Control-Command-W now closes the focused
  code, shader, or scene tab, and Command-W works for focused shader tabs. #3055

- Fixed debugger controls becoming unreachable when the bottom panel was
  collapsed. #3040

- Fixed debugger navigation stealing keyboard focus whenever execution stopped
  or stepped. #3094

- Fixed the .NET debugger stepping into generated or framework code and
  attempting to open unavailable source files. #3104

- Fixed dragged `@onready` references using the engine type instead of a node's
  custom `class_name`. #2747

- Fixed the remote inspector showing an engine class instead of a script's
  custom `class_name`. #2751

- Fixed the Create Script dialog jumping as its state changed. #3059

- Fixed the Inherit Node dialog showing an incorrect floating-card background.
  #3058

- Fixed the Add Node dialog showing an oversized scroll indicator beside long
  inheritance chains. #3085

- Fixed a stray scroll indicator appearing beneath Scene tabs. #2949

- Fixed inspector controls stealing focus and showing unwanted focus behavior.
  #2891

- Fixed the debugger REPL prompt not lining up with echoed output. #3078

- Fixed Command Palette getting stuck in command mode or opening from a hidden
  text editor. #3086

- Fixed the Learning Center retaining the previous section's hero thumbnail
  after switching sidebar groups.

- Fixed the AI provider sign-in empty state not filling the available navigator
  area. #3041

- Fixes DirAccess: don't silently revert res:// change_dir when resource_path is
  non-normalized #3105

## Build 1836 (July 17, 2026)

### Improvements 

- Reworked the New Scene dialog to clarify creating a new root or inheriting
  from an existing scene - and dropped the annoying jumping behavior. #2787

- Recent Projects will always display full project paths and show exact paths on
  hover. #3022

- Upgraded PiSwift to v0.80.10 which includes the latest GPT models - we have
  still not cleaned up the list of models, it is too extensive, will clean up
  soon.

### Bug Fixes

- Fixed Skeleton3D scaling changes not remaining undoable in Transform Mode.
  #2776

- Fixed a spectrum of race conditions on the PiSwift agent - too many ways that
  were easy to deadlock the UI, removed.

- Added a gizmo-free Select Mode to the 3D editor and renamed the original
  Select tool to Transform Mode, with dedicated keyboard shortcuts - this is a
  change we missed from Godot https://github.com/godotengine/godot/pull/101168
  #2776


## Build 1827 (July 16, 2026)

- Added file-size information to the Asset Browser, calculated only when needed
  to keep browsing responsive. #2632

- Improved AI conversations with selectable transcript text, grouped related
  activity, and smoother automatic scrolling while responses stream.

- Improved the signal connection sheet with a clearer grouped layout for
  methods, source paths, signals, and targets.

### Fixes

- Fixed the code editor dropping keyboard input after extending a selection
  backward with Shift. #3033

- Fixed the `xo` command sometimes reporting that no Xogot instances were
  running after its background service restarted.

- Fixed AI edit commands sometimes rejecting valid replacement instructions
  instead of applying them.

- Fixed Retry failing after a connection error left the conversation in an
  invalid state.

- Fixed overlapping Coding Assistant interactions that could start runaway
  background work.

- Fixed the code editor dropping keyboard input after extending a selection backward with Shift. #3033


## Build 1812 (July 15, 2026)

### Improvements

- Very early: Added a built-in Coding Assistant with persistent project
  conversations and “Fix with AI” actions.   It stores credentials on the
  Keychains

  The coding assistant is based on PiSwift/pi.det.   To use it, you need to
  either log into an existing known provider and we even include a version so
  run against your local LLM if you want.

  The UI is still not finished, we are aware that some places are overwhelming
  (like the amount of LLM providers and models that PiSwift surfaces), we will
  be tuning this.   

- Git gained LFS support. Expanded Git LFS with tracking rules, file and lock
  management, transfer progress and cancellation, large-file warnings,
  integrity checks, pruning, and File Browser status badges (#3013).
  
- Git tied the room together with some important actions that were missing:
  including cherry-pick, force push, branch and remote deletion, refreshed
  pulls, and commit and branch details in the Inspector (#3014, #3015).   The
  inspiration, once again, was Xcode.

- Added support for creating, assigning, and opening built-in scripts directly
  from Resource properties (#2953).

- Inspector properties can now be rendered in the same modes that Godot
  supports: localized, GD-script styled (they call it raw) and the current
  system ("Model Options")

- Improved Inspector performance by caching valid property types and added
  localized property names (#2990, #1631).

- Updated editor window titles to display the project name instead of its
  directory (#2995).

- Expanded localization across the editor, including the Bottom Bar (#3016).

- Dropped the ugly icon that we used in the text editor gutter, which was taking
  extra space.   Now, we use Monaco's CodeLens, so you get a hint above your
  function.    Not sure if it is obvious enough or not.

- Not visible in this build, but we started to make Xogot Sandbox-friendly for
  distributing eventually on the AppStore.  The downside is that it will have
  many of the same limitations that the iPad has (like no .NET, no third party
  dynamic library extensions).

### Bug Fixes

- Fixed a frequent crash during shutdown caused by deleted 3D gizmo objects
  being accessed (#3006).

- Fixed a crash that could occur after selecting an imported GLB model (#3019).

- Fixed embedded games being incorrectly sized or partially hidden behind the
  bottom panel (#3009).

- Fixed the macOS Attach Node Script dialog, including class selection,
  confirmation controls, inheritance paths, and state restoration when switching
  modes (#3028).

- Fixed Project Launcher focus problems and improved the display of projects
  with duplicate names.


## Build 1773

### Improvements

* New: Git support, available in the "Integrate" menu and as the "Source Code
  Navigator" on the UI.   Documentation at:
  https://docs.xogot.com/documentation/xogot/macsourcecontrol

* Project launcher "Open with Git" now clones, rather than just downloading a
  copy of the game, so it integrates with Git.


* AssetBrowser: you can now use checkboxes to toggle the file types you want to
  see (#2955)

* AssetStore: you can now import plugins from the local disk, without a network
  (#2979)

* Input Map forms have been revamped, rather than walls of text, we now provide
  visual cues for their features.

### Fixes

* Fixes the control positioning for toolbar items (the rider bug, #2994).

* Fix NewScene inherits list row overlaping

* Fixes a crash in the wild when closing Xogot:
  https://github.com/xibbon/Xogot/issues/3005

* 
## Build 1752 (July 5th, 2026)

### Improvements

* Input Map settings now allow you to import settings from another project, so
  you do not have to do this by hand (#2781)

* Input Map now comes with a list of templates, so you can quickly get up and
  running with some common input settings, or save your own custom settings (my
  suggestion on #2781).

* We now detect if a user unpacks a binary addon in the project, and rather than
  entering an obnoxious loop that would have the system ask you to move the file
  to the trash or ignore it, we now detect this scenario and offer to remove the
  Quarantine flag from the files for you (#2980).

* Performance optimization in the inspector, it should be slightly faster, in
  our synthetic tests, we reduced the time to render in ms from 300->273,
  1110->761 and 295->268.

* Code Editor now has a small diagnostics window so we can diagnose problems
  with LSP.

* Keybinding and View menu reorganization: the View Menu now has two submenu
  entries, one for navigators - which is similar to Xcode's navigators and the
  hotkeys are command-number for the various navigators.   And the Editors which
  are Godot's 3D/2D/script/GameView and use command-control-number (which
  happens to be the same binding Godot uses, this is a change as it used to be
  command-number).   Additionally, the numbers in the navigators match the
  numbers in Xcode for those familiar with them, so there are a couple of gaps
  in the numbering for features that Xcode has that we lack, but should help
  folks' muscle memory.

* Adjusted the SpriteFrameEditor to be more Mac-centric.

### Fixes

* Fixes a crash at project shutdown (#2985)

* Fixes a race condition on the text editor that prevented the code-editing
  features that relied on the Language Server Protocol to work reliably.
  Sometimes it would fail to start and you would not get any of those benefits.
  This provided things like contextual help on types, indentation and support
  for sticky scroll, context aware code completion, live errors and warnings in
  the text editor.  (#2974)

## Build 1745 (July 2nd, 2026)

### Improvements

* We now show the line and column number in the status bar when editing text
  files.

* New: errors and warnings are displayed on the toolbar, and a new Issue
  Navigator like the one in Xcode can be used to navigate through the issues of
  all open files.

* More battery saving changes: Godot relies on polling the 3D and 2D editor for
  changes to reflect those changes into the inspector.  We now suspend that
  polling when Xogot is not in the foreground.


### Fixes

* Attach script dialog was jumpy as you typed filenames and it validated -
  fixed (#2969)

* Fix inspected file/resource vanishing from Inspector on save (#2967)

* Improves the breakpoint parser.

* Opening Theme Overrides will no longer auto-set unset colors to black.

* Folding of code will no longer fold empty lines.

* Fixes a long standing visual-notification that would popup when saving a file
  with errors.   This will no longer show up as a popup.

* Fixes the "NodePath" property editor.

* Removed a benign debug message that could spam your output (cursor setting)

* The Monaco editor will no longer shift/unshift text that contains markers on
  the gutter depending on the parsing success.

## Build 1736 (July 1st, 2026)

### Improvements

* GameView will now show "Start" buttons depending on the context, so it will
  show "Start Here" and "Start in new Window" when those apply, but "Start" for
  cases where only an external window applies.

* You can now right-click on a file on finder, and it will open a new instance
  of Xogot if one is already running (#2900)

* Resource Editors now display an indicator if resources are shared to make
  it more clear that you should make them unique.   Also, wired up the "Make
  Unique Recursively" if there are nested resource to the same menu, which is
  more discoverable.

* Holding the command key while dropping a resource will also automatically make
  it unique.

* Add Node dialog now has selectable text for your cut and paste delight.

* Scene and Target Selector font is now .body, like Xcode 27.

* Resources now will be flagged if they are shared, and a right-click button
  lets you choose how you want to uniquify them, or a simple tap uniquifies
  recursively (#2966)

* Moved "Prefer Godot Icons" to Appearance.

* Scene Selector now offers a search bar

* Scene selector now shows the last four recent scenes used.

* Asset Browser: you can now tag assets as "Hidden" to not see them.

* Project Launcher will incorporate your system Godot projects in the list as
  well (#2957)

* Performance: selecting a new node shaved 120ms from selection.

### Fixes

* AssetBrowser: Command-A will select all items on the view (#2946, #2943)

* Asset Zoo generator: fixes ugly label names (#2944) and no longer produces
  warnings when reloading (#2945).

* Fixes a user-after-free crash (#2951)

* Add Node will now respect "Prefer Godot Icons" #2958

* Add node fixes the glitches in rendering certain icons that looked like just
  "3D" instead of the actual icon (#2959)

* Fix Saving resource ends up in wrong directory (#2960)

* Fixes last focused scene is reset after quit/relaunch (#2950)

* Fixes Command Palette not having the full row of text be clickable (#2952) and
  also on Input Map.

* Manually creating a GDScript as a resource now triggers our UI (#2968)

* Fixes a bug that prevented a node from being edited if the Node was flagged as
  Mode = .disabled

* Create Script dialog will now auto-select the filename without the extension
  (#2970)

* Fixes the placeholder and label rendering for string editors in the settings
  page and other places that use the settings mode.

* Restores compatibility with Godot with four obscure APIs that we broke two
  years ago - found via an automated audit.

## Build 1709 - Beta 2 (Jun 29, 2026)

### Improvements

* We now will auto-throttle when Xogot is placed in the background and will
  reload plugins when we are re-focused.

* Added support for reloading scenes and other resources if modified externally
  - and offer options for each modification.   This completes the auto-reloading
    feature across the board.

* Graphs in various places will now ensure that at least a portion of the graph
  is visible, even if you had manually saved it without any visible data.   Also
  graphs now have a button to auto-fit the graph into the canvas (AnimationTree,
  AnimationState)

* We now show the icon for the game you are running when you launch your game as
  a separate window.

* Launch: ProjectSelector: focus the first item on the list, not a useless
  pre-list item

* Will now auto-open a script after being created.

* xo can now be used to get the console output of a running game.

### Fixes

* Command Palette is now truly contextual when it comes to text editors, before
  it would only be contextual if manually activated from the text editors.

* Fix FilePad collapsing destination folders parent during drag and drop

* Fixes an animation editor crash in the wild.

* Fix Github download problem when the project did not have a "main" branch
  #2938

* Fixes a compatibility problem with extensions that used the ProjectSettings
  API (LimboAI).

* Fixes the icons on the inspector diverging from the icons on the
  scene tree display.

* When using Godot icons, we now pick the right style for dark/light modes.

* Toolbar items should no longer take over the whole editor space.

* Code Editor: Fix to highlight AND, OR keywords

* Running games stop if you quit Xogot.

* Fixes CMD+delete to deletes file instead of selected node if the file pad has
  the focus (#2909)

## Build 1690 (Jun 27, 2026)

### Improvements

* Added support for Sequoia (macOS 15.x) machines.

* Debugger input line now accepts LLDB-like commands, rather than pure
  expressions.

* Debugger error report now uses a popover instead of a sheet, which looks and
  feels nicer.

* Improves the layout of the Font Importer.

* ShaderEditor now uses the Command Palette instead of the old QuickOpen dialog.

* Surfaces MacOS panning settings for the 2D editor, to add support for
  customizing the scroll wheel.

* Tooltips for inspected properties now show the GDScript signature on the
  inspector.   And they also show enum cases in dedicated lines.

* Project setting properties will now display the path of the property they
  modify.

### Fixes

* Fixes Live Debugging, now properties set in the inspector and changes done in
  the editor are pushed to the running program.

* Fix Script Editor: deleting script or renaming keeps script tabs out of sync
  (#2907)

* Hardening of "xo" as it was attempting to issue commands before Xogot was
  ready.

* Fixes a scenario where sometimes launching a game would leave an orphan empty
  window on the screen.

* Fixes Quick Load not attaching script to node (#2911)

* Menu for Debug/Step/Step Into should be enabled now.

* Fixes StickyScroll background (#2915)

## Build 1667 (Jun 25, 2026)

### Improvements

* CodeEditor: Adds support for configuring the Monaco editor Sticky Scroll
  functionality.

* Command Palette performance updates and rendering touchups for shortcuts.

* UI improvements: adjusted the fonts for the file and inspector to match the
  scene that are not the .primary color, but the .sidebarTextColor, which
  makes it a touch softer on the file names, and the headers on the inspector.

* AssetBrowser performance tuning

* GameView will recenter fixed size rendering if it fits, rather than letting
  bottom objects cover it.

* AssetPlacer: Zoos can be created from the selection on the asset browser, not
  just the assets in the scene.

* AssetBrowser: supports shift/command-click selection.

### Fixes

* Improves the rendering of our own composite icons (like "AudioListener3D")

* Fixes a family of crashes related to our "xo" command triggering operations
  before the editor was ready.

* Fixes Mac: Inspector sometimes mixes up two objects in EditorInspectorView
  (#2881)

* Fix theme bottom panel going under sidebar and inspector

* Fix typed arrays defined in script default to Int (#2892)

* Fixed typed array edit.

## Build 1642 (Jun 23, 2026)

### Fixes

* Mac: fixed the editor jumping to the func line

## Build 1638 (Jun 23, 2026)

### Improvements

* Run Instances: hardening, we now only allow 20 instances of Godot to be
  launched at once.

* AssetBrowser: vastly revamped the creation of thumbnails for 3D scenes, your
  objects should be better framed, and frozen in time, rather than having
  artifacts from scenes that might have had animations or particles.

* AssetBrowser: it will now automatically create thumbnails for assets on
  demand, rather than having users manually tap the "Reload" icon.   This
  feature can be disabled from settings.     It comes with various throttling
  systems to prevent the system from burning CPU unless you are actually
  browsing the assets in question.

* Added support for restarting an editor session for properties that require a
  restart with a prompt.

* Auto-saving: now we auto-save both source code and scenes by default on
  various operations: attaching scripts, closing scenes, running the program and
  focusing out of Xogot. The old behavior is still available from the settings
  menu (addresses feature requests #2863, #2862)

* Auto-loading from external changes: text files are now reloaded automatically
  if they are modified outside the editor but users can choose to ignore the
  changes on disk.

* AssetBrowser now supports keyboard navigation.

* Some focus glows were removed that looked very unappealing.

* AssetLibrary: add support for importing from a local file in addition to
  downloading from the Godot Asset Library.

* Command Palette: now features a history feature, pressing the up-arrow key
  will get you the previous actions or searches that were used.  We also now
  route the Monaco command palette to the unified one.

* FileBrowser now uses blue icons like Xcode for folders.

### Performance Work

* AssetPlacer: reduce battery usage when we are not in active placement mode,
  improved responsiveness of keyboard navigation, and scrolling speed

### Fixes

* Changes to the selection sync, users were a bit confused by the behavior when
  they double-clicked on a source file, which changed the selection, but going
  from the script editor to the scene showed a highlighted item, but the selection
  was still the file - this is closer to Godot Fixes #2855, #1808, #2851.

* Fixes a Project Settings and Import dialog crash: this was started to happen
  on the wild (#2850, #2884)

* Delete all breakpoints will now delete all breakpoints, not just those in the
  currently open text editor (#1989)

* Small style improvement to "Snap" in 3D editor (#2874)

* Fix project layer warning spam on load

* Fix Mac: Monaco colors some variable declarations incorrectly #2869

* Fixes command palette to not auto-select text like ":" and ">" when explicitly
  triggered as shortcuts.

* Fix Mac: Monaco editor not respecting indent strategy #2880

* Fix Mac: Inspector sometimes mixes up two objects in EditorInspectorView
  (#2881)

* Fixes the FilePad/ScenePad keyboard navigation and selection.

## Build 1611 (Jun 19, 2026)

No feature changes, merely a build that has a matching dSYM tracked, so we can
figure out what the crash reports are telling us - we accidentally disabled it
in recent builds.

## Build 1609 (Jun 19, 2026)

### Improvements

* Code Editor now supports code folding of #region/#endregion sections in
  GDScript

* The asset browser produces much better results for 3D assets than before:
  better framing, and better results based on stable renderings.

* You can now configure whether you want automatic asset thumbnail generation
  done (it default to true)

* Fine tuning for the Asset Placer, and localization is now in place.

* Animation Tracks for operations like "3D Position" that did not have a label,
  now carry the name of the action ("3D Position").

* Improvements on Advanced Scene Import for Mac, and rotation fix on mac.

### Fixes

* Collision chip picker does not show layer label #2849

* Triple quote string unterminated when actually valid #2853

* Fixes a crash on Project Settings Import Default.

## Build 1595 (Jun 17, 2026)

### Improvements

* New Asset Placer integrated into our Assets Tab for placing 3D elements on the
  UI with various options - we are working on documentation for this.

* Standardizes the breakpoint icon across the board, and it is now always
  present like it is on Xcode.

* Adds support for Editor insets, as plugins can add additional toolbars to the
  editors - we now avoid those surfaces with our floating toolbars.

* We use a bold font to signal the selected editor mode (2d, 3d, script, game).

* Slight menu reorganization.

* VanillaMac target is no more: rather than having a separate target, Xogot will
  now use a setting that you can change on the GameView to determine whether to
  run inside the editor or a dedicated window.

* Font Importer: UI touchups.

* Add support for opening projects with quarantined files, and give the user the
  option to remove the quarantine attribute.

* We no longer show the focus ring around various Xogot containers.

### Fixes

* Color slides now work correctly (#2829)

* Do not add "Make Scene Root" to the menu for the root node.

* Fixes the rendering of Godot's documentation that included URLs in various
  places that showed contextual help.

* Stops the New Scene Window to jump when inheriting a class (#2832)

* Improves the reliability of rendering shader previews, which might update a
  frame later.

* The code editor will now refresh errors properly #2837

* Fixes deleted scene reappears on disk when running the game if its editor tab
  is still open #2845

#### Asset Placer

The built-in asset placer is available for 3D objects from the "Asset" tab, and
it allows you to easily control the object placement for assets in the

Placement modes:

  - Free / Grid / Surface (raycast + align-to-normal) / Vertex (screen-space
    corner snap) / Spline.

Transform & paint:
  - Continuous rotation with snap modes + orientation/scale presets; random
    rotation, tilt, and scale; axis flips.
  - Paint mode (hold-drag with spacing), scatter radius, and a volumetric
    brush (texture-mask falloff/density). Random-from-multi-selection.

MultiMesh & collision:
  - MultiMesh mode batches placements into MultiMeshInstance3D (GPU
    instancing) for dense scatter; 'Generate Collision' builds per-instance
    bodies for a batch.
  - Auto-collision on place: Static/Rigid/Character/Area bodies x
    Trimesh/Convex/Box/Sphere/Capsule shapes.

Other:
  - Material override (replace / next-pass), Asset Zoo, and per-session
    config persistence (UserDefaults).
  - Spline system (XogotUAPPath, a Path3D): per-layer scatter/deform along
    the curve (MultiMesh or individual nodes), bake-to-nodes, terrain
    drop/conform/subdivide, smooth/sharpen.
  - Undo/redo wired for placement, MultiMesh strokes, spline
    create/delete/bake, Asset Zoo, and generated collision.
  - Numeric inputs reuse the inspector/settings editors (ValueEdit /
    GroupNumericInput) so they match the rest of the app on Mac and iOS.

## Build 1575 (Jun 15, 2026)

### Improvements

* Managed to get the EditorProgress view to give us updates while loading.

* Preserve the native AnimationTree tab when Godot reports AnimationPlayer
  visible as a side effect while AnimationTree is already selected.

* Text Editor: added Line Height configuration option.

### Fixes

* Fixes Editing custom data layers (#2818)

* Right-click context menu on the scene tree now is bound to the right-click
  location, not the selection.

* You can now resize Windows created from Godot with the flag to resize

* Fixes external dialogs and windows that were being rendered at the wrong zoom
  factor, and were not positioned correctly on the screen.

## Build 1569 (Jun 14, 2026)

### Improvements

* Make it so that rather than hiding the "Attach Script" option when there is a
  script and hoping the user discovers the scroll button offers those options,
  we add a new "Script" menu and add the sub-options there (#2815)

* Make it so we can always show a breakpoint toggle in the UI, regardless of
  whether the program is running, like Xcode and tunes the bottom panel
  rendering

* Import performance: we re-enabled the multi-threaded importer, and you should
  get more feedback during long imports (#2810).

* Project launch: additional code paths like Open Recent and Open Project will
  check for versions and prompt to backup or continue editing.

* Handle a scenario where plugins would display new windows instead of dialogs,
  which were not supported before - this was necessary for the Terrain3D plugin.

### Fixes

* Fix Issues with render script documentation (Public #133)

## Build 1564  (Jun 13, 2026)

### Improvements

* Unified Debug/Output pad, like Xcode has.

* CodeEditor: rounder breakpoint markers, the gutter for line numbers does not
  waste so much space.

### Fixes

* New Folder inside EditorFileDialogView did not work. (#2802)

* Open Documentation was ignoring the attached script documentation (#2804)

* Reload project now reloads a project as expected (#2805).

* Fixes loading of node types defined in external extensions.

## Build 1557 (Jun 11, 2026)

### Improvements

* Adopt the Xcode 27-like style for the top-level shell

* Performance tuning for the startup sequence that on my hardware dropped 2
  seconds from the startup sequence and reduced memory usage.   This was
  achieved by avoiding a duplicate theme setting at the end of the sequence,
  avoiding the use of compressed fonts, and replacing UI code with our own
  SwiftUI code.

### Fixes

* Exclude Xogot types from the user-visible types that can be instantiated,
  fixes #2786

* Fix iOS: make debug line scrollable #2789

* Dismiss the login UI, so we don't get stuck in a login loop

* Allow drops of resources into the godot editor views, fixes
  https://github.com/xibbon/XogotIssues/issues/128

* Fix GridMap showing in bottom tab when no GridMap is active

* Fixes crash in the wild #2792

* Fixes various TileSet paining bugs that were introduced in the 4.6-based
  release.

* Fixes Mac scene running settings not working properly (public #129)

## Build 1528

### Improvements

* Material and Texture2D previews tune ups for the inspector.

* Godot Asset store now supports the verified badge.

* Shader previews now draw colored regions to help you keep track of the preview
  and the line of code.

* Performance improvements for settings dialogs.

* Added support for plugins registering toolbar docks.

* Brings a handful of Onion animation support from 4.6 to our UI

* New: our new Font Importer has landed.

* New: new undo history browser had landed.

### Fixes

* Fixes a crash for scenarios where we only partially loaded third-party addon
  extensions.

* Works with users that were using SwiftGodot-based plugins

## Build 1505

### Improvements

* Our welcome page now has links to the Learning Center, videos and tutorials.

* You can now resize the time of an animation in the AnimationPlayer
  visually, you do not have to type in a value (#2729)

* You can now copy entire values from categories and sections and paste them on
  other categories/sections (borrowed from the upcoming Godot 4.7)

* Large enumeration values now show a search box in addition to a popup.

* Monaco commands are now available when you trigger the command palette  with
  Command-Shift-P  and we will now display the shortcut values to trigger that
  command.

* You can now right click on the scene tabs to get a number of common operations
  on a scene (borrowed from the upcoming Godot 4.7)

* We now have a MacOS/iOS native GridMap placer UI, this replaces the Godot
  GridMap placer.

* Setting breakpoints on canvas_item shaders will now show a preview of the
  texture being assigned at that point in time (borrowed from the upcoming Godot
  4.7)

### Fixes

* Fixes Action Input renaming, it was difficult to rename a field as we kept
  resetting the value (#2571).

## Build 1483

In this release, the "Xogot" 3D Navigation setting has been updated to mirror
the behavior of Reality Composer, this is very close to what you would get on
the iPad and feels like the right approach and what we feel integrates best with
the trackpad, common on Apple platforms.

The bindings are as follows:

### Trackpad Bindings

* Two finger pan: pan
* Press-drag: rotate
* Press-shift-drag: selection
* Press-drag + Option: zoom
* Two finger drag: rotate around camera

### Magic Mouse Bindings

* Click-drag: rotate
* Two finger pan: pan
* Right-click drag: rotate around camera
* Finger pan: pan
* Click-drag + Option: zoom


## Build 1476 (June 1st, 2026)

### Features

* Learning Center: added more samples and we have been updated the existing ones
 to  Godot 4.6.

 * Code Editor: changed our zoom keyboard shortcut to Command-[+/-]
   instead of Command-Shift-[+/-]

* Code Editor: you can now pick any font size, you are no longer limited to the
  limited selection we inherited from our iPad choices.

* The inspector now evaluates GDScript extensions in numeric fields.   Prefix
  the value with "=" to force an evaluation as an expression.   Otherwise, if
  your input cannot be parsed as a number, we will try to parse as an
  expression.  Fixes #369

* AnimationPlayerEditor gets support for AnimationMakers.

* AnimationPlayerEditor gets shift/command-click selection for keys (#2733)

* UI work to improve the Particles2D Emission Mask Dialog, Rename dialogs,
  various popups that had a debug blue labels left behind and EaseAnimation.

### Fixes

* Fixes a crash when closing the editor with Command-Q

* Fixes a crash in the wild with a race condition when updating documentation.

## Build 1462 (May 29th, 2026)

### Features

* Clicking on the close button will now close the project, not just the active
  scene.

* We will now warn users if they close a scene or project and there are unsaved
  changes.

* An obscure feature in Godot that shows optional panels has been implemented
  (PROPERTY_HINT_GROUP_ENABLE for those following at home)

* We now have proper help popovers on Mac (also fixes
  https://github.com/xibbon/XogotIssues/issues/113)

* Enter-to-rename is now available on the ScenePad as well (it was only
  available on the FilePad, but this oversight has been remedied).

### Performance

* Major performance optimization on the Scene and File pads by reducing busy
  work.

* Major performance upgrades to the inspector, they were not very noticeable day
  to day, but they would turn up during our profiling and were noise that we
  decided that was better to fix now, so we could focus and tune better in the
  future.   So this is done.

* Then on Discord, an observant user found that our Array editing on the
  inspector left much to be desired.  And by much, I mean, it would take two
  seconds to update a cell.    This abomination has been fixed and updating
  array values is now instant.

* Performance improvements to the AudioImport view.

  * Improved the performance of editor progress updates.

### Fixes

* Fixed: "Unable to stop the game on the remote device when using Xogot Connect
  to Xogot on iPhone"  https://github.com/xibbon/XogotIssues/issues/125

* Closing a scene tab should be faster

* Fixes "File/Open Project" sometimes failing to open.

* Fixes a crash that was happening in the wild to users of the AnimationEditor.

* Mesh and Material previews now update immediately in the inspector.

* Fixes that used to crash our remote interface.

* GLTFExportView now works on Mac.

* QuickOpen now works as intended, before it would filter incorrectly the files.

* Fix iPhone: Shader editor keyboard issues #2720

## Build 1444 (May 27, 2026)

### Improvements

* AudioImport Advanced Settings: new design for the UI.

* Scene Import Advanced Settings: updates Skeleton bone preview: fix transform,
  depth rendering, and skin binding so bones display correctly over the mesh and
  animate with the model.

* Scene import parity: add zoom input, live loop-mode editing, timer lifecycle
  fixes, MultiMesh handling, and material extract auto-disable to match native
  Godot behavior.

* Inspector: now we display a live audio preview component (#1288)

* AssetBrowser: audio files will now include the runtime in the display.

### Fixes

* Fixes a crash when editing a material

* Fix Skeleton3D: editing bone dots doesn't work in edit mode #2706

* Prevent panels from auto-closing the first time you instantiate an object of a
  given type there (recent TestFlight regression).

* The new Material Preview will update instantly, instead of having a delay.

### iOS Fixes

* Fixes a crash during undo in Runestone in the wild #2698

* Improves the layout of the asset browser for small screens (#2704)

* Implemented "Show in Files" #2705 from the FilePad.

## Build 1431 (May 25, 2026)

### Improvements

* The Embedded Game preview now supports configuring different stretching modes.

* AssetBrowser: you can now preview audio from the asset browser.

* AssetBrowser: can now batch generate previews for 3D models.

* Refined Inspector view, it is more bubbly than ever on Mac, and tasteful
  titles and subtitles are added and the old and amateur header is gone.

* AudioImporter: performance optimization when playing back audio, it was
  choppy - and now it is not.

* The inspector will now show a subtle dot do show you which properties have
  values that are not the same as the default property in Godot.

* When you hit a breakpoint, we will actually show you the code where you hit it
  - rather than letting you figure this out on your own #2690

* We now have a nice, interactive and native SwiftUI Texture viewer instead of
  the old static image that was not much fun.   We also made a native Mesh
  previewer which allows us to use two icons and gives us control to spice this
  control up.

* Users of the WASD/QE regiment will now be happy to find that two-finger press
  will honor those keystrokes.  We salute your service.

### Fixes

* Fix Mac: we are switching to the 3D editor view when resuming the game on My
  Mac mode. #2678

* SignalPad: Fix Mac: we are switching to the 3D editor view when resuming the
  game on My Mac mode. #2678

* Can now load projects that use SwiftGodot (before those projects were clashing
  with the built-in version) - for real this time.

* Small fixes in the UI of our Scene importer to bring it to Godot parity.

## Build 1422 (May 23, 2026)

### Improvements

* SceneImporter: improve parity with Godot, just a fix to an old gap.

* Add support for "Run last build", by using Control-click on play, or
  Control-Command-R, this prevents a build and install steps, similar to what
  Xcode provides.

* Code Editor upgrades: it should no longer lose your position when switching
  tabs and vast memory reduction.

* Report navigator should be localized now

* Can now load projects that use SwiftGodot (before those projects were clashing
  with the built-in version).

* Some work towards styling the inspector for the Mac

* The Inspector can now be resized.

* Should better track projects

## Build 1417 (May 23, 2026)

### Improvements

* Find and Replace has been implemented, along with Find All  (#1909, #1628)

### Fixes

* Fixes debugging on iOS, it was previously not attaching, depending on your
  IPV6 network tunnel.

* 3D Navigation settings should now work, but most importantly, this fixed a
  keyboard input issue on MacOS, so it should solve various small problems.

* Fixes Mac debugging for the "My Mac" configuration.

* Fix TileSet: Selecting TileSet objects in inspector makes bottom panel TileSet
  option disappear

* Fix Xogot Mac: TileMap painting is not working as expected Public #120

* Fix Xogot Mac: Tile Set physics UI is flipped #2671

* Uses a different configuration name fixes public #122

* Fixes the size for TileMapEditor

## Build 1408 (May 21, 2026)

### Improvements

* Camera Preview button is now part of the Xogot toolbars (it was previously
  hidden by our toolbar)

* Running a game in the embedded player will now grab the input for that window (#2662)

* 3D Navigation can now be properly configured - we are still working on what
  the "Xogot" profile default will be.

* Open project will now launch a new window, rather than replacing the current
  one.

###  Fixes

* Small touch: two small pixel lines had sneaked upon us in the AnimationPlayer,
  and would let some background show behind them.  This transgression has been
  rectified (#2526)

* A duplicate menu entry has been removed.

## Build 1401 (May 20, 2026)

### Improvements

* Output View now has some additional filtering options (merge duplicate lines,
  filter by kind).

* Will now validate projects before attempting to start it and give the user
  guidance.

* Particles2D's EmissionMaskDialog is now a SwiftUI dialog.

* Learning center downloads can now be canceled.

* Unified show tabs/show spaces into one on MacOS, as we only support one.

### Fixes

* Drag and drop would temporarily leave 3D elements on the screen

* When Xogot fails to start, it will show the error log, and offer to restart.

* Running w/o a main scene configured now lets you define one, it was broken.

* Tapping on the Xogot icon will always bring the launcher window to the foreground.

* Fixes a crash with some extensions.

    Fix Script generation: Picking a folder and causes name to disappear and resets the template settings.

* Right-size the bottom panel windows that were coming up at twice their height.

* We now forward mouse motion events to the editors, we were not previously and
  it manifested as the 3D gizmo not working.

* No longer surfaces pads on the extensions that were supposed to be shown on
  demand.

* Various improvements to the navigation presets in the 3D editor.


## Build 1379 (May 19, 2026)

### Improvements

* New Export Scene menu with gLTF and MeshLibrary options

* New SwiftUI-based implementation of the Dependency Editor.

### Fixes

* Now it return to active tab when Local Editor run is stopped #2636

* Project Settings switching between segmented picker and picker #2639

* Fixes a long-standing leak

* "Vanilla Mac" now supports game controllers.

* Prevents console spam when you pause a running game in the embedded window
  (#2629)

* iOS/Mac: fixes a crash that could be triggered by a script reload during
  import (#2644)

* Fixes a crash triggered by switch inspector values (#2646)

* iOS/Mac: Fixes a crash when selecting elements in the debugger in the 3D
  viewer (#2645)

## Build 1368 (May 17, 2026)

### Improvements

* Xogot will now warn you if you are opening a project with different versions
  and offer to make a backup copy or a zip file of your project

* xo command now surfaces additional commands for scene delete, scene rename,
  node array append/remove, resource create/update/delete, project autoload,
  project shader-global, debugger control.

* Improves the semantics of in-place node renaming.

* Settings windows for projects and Xogot are also reachable from the Window
  menu, and they now work.

* New native DependencyError window (#1723)

## Build 1359 (May 16, 2026)

* Fix Mac: cmd + R stays on editor tab #2630

* Learning Center now displays its content


## Preview 1

Initial Release
