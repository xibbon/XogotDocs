# Conditional Breakpoints

Stop the game only when a condition is true, skip the first hits, and run
actions when a breakpoint is hit.

## Overview

A plain breakpoint stops the game each time that the line runs. In a function
that runs every frame, this is too frequent. A conditional breakpoint gives you
more control. You can:

- Stop only when an expression is true, for example `health <= 0`.
- Ignore the first hits, and stop on a later hit.
- Run one or more actions when the breakpoint is hit: write a message to the
  Output pane, speak a message, play a sound, run a debugger command, or run a
  shell command.
- Continue the game automatically after the actions run. Use this to log values
  without stopping the game.

Xogot uses the same breakpoint editor for GDScript, Swift and C#.

## Availability

Conditional breakpoints work with GDScript on iPad, iPhone and Mac. Swift and
C# are available only in Xogot for Mac, so conditional breakpoints for these
languages are also available only on the Mac.

| Feature | GDScript | Swift | C#, Local Editor and My Mac | C#, simulator and device |
| --- | --- | --- | --- | --- |
| Condition | Yes, Godot expression | Yes, Swift expression | Yes, C# expression | No |
| Ignore count | Yes | Yes | Yes | Yes |
| Actions | Yes | Yes | Yes | Yes, see note |
| Automatically continue | Yes | Yes | Yes | Yes |

> Note:
> A C# game on a simulator or a device runs on NativeAOT, and Xogot debugs it
> with LLDB. LLDB cannot evaluate C# expressions. Thus, you cannot use a
> condition there, and an `@exp@` expression in a message shows an error.
> Ignore counts, sounds, spoken and logged text, and shell commands work. The
> breakpoint editor shows a notice when this limit applies. See
> <doc:mac_dotnet>.

The **Shell Command** action is available only on the Mac. A breakpoint that
has a shell command keeps it when you open the project on iPad or iPhone, but
the action does not run there.

Other file types, such as shaders or text files, accept only plain
breakpoints.

## Add a conditional breakpoint

On the Mac:

1. Right-click the gutter next to the line, to the left of the line number.
2. Select **Add Conditional Breakpoint...**.
3. Type the condition, and set the other options that you need.
4. Click **Done**.

On iPad and iPhone:

1. Touch and hold the gutter next to the line.
2. Select **Add Conditional Breakpoint...**.
3. Type the condition, and set the other options that you need.
4. Tap **Done**.

To change a breakpoint that you already have, right-click it, or touch and hold
it, and select **Edit Breakpoint...**. The same command is in the context menu
of each breakpoint in the Breakpoint Navigator.

The context menu also has **Enable Breakpoint**, **Disable Breakpoint** and
**Delete Breakpoint**. A disabled breakpoint keeps its condition and actions.

## Breakpoint options

### Name

The name is optional. When a breakpoint has a name, the Breakpoint Navigator
shows the name in place of the function name. You can also put the name in a
message with `%B`.

A name cannot start with a digit, and it cannot contain spaces.

### Condition

The condition is an expression. The game stops only when the expression is
true. Leave the field empty to stop each time.

The language of the expression is the language of the file:

- **GDScript**: A Godot expression, the same type of expression that you type
  in the Evaluator. It can read the local variables of the function and the
  members of the object. It cannot assign values or contain statements.
- **Swift**: A Swift expression. LLDB evaluates it.
- **C#**: A C# expression. The managed debugger evaluates it.

Examples:

```gdscript
health <= 0
enemy != null and enemy.name == "Boss"
position.x > 1000
```

Keep the condition simple. The game evaluates the condition each time that the
line runs, so a slow condition makes the game slow.

If the condition has an error, Xogot does not ignore the breakpoint. For
GDScript, the game stops at the breakpoint, and the Output pane shows the
error, for example:

```
Breakpoint condition error at res://player.gd:42: Invalid named index 'hp'
```

For Swift and C#, the debugger reports the error when it sets the breakpoint.
The Breakpoint Navigator shows an orange warning triangle next to the
breakpoint.

### Ignore

Type the number of hits to ignore before the game stops. If you type 3, the
game ignores the first three hits and stops on the fourth hit.

Xogot counts only the hits where the condition is true. Thus, "ignore 9 times
when `health <= 0`" stops the game the tenth time that the line runs with
`health <= 0`.

The hit count starts again at zero each time that you run the game.

### Action

Click **Add Action** to add an action. Use the + and − buttons next to an
action to add or remove actions. Xogot runs the actions in sequence, each time
that the breakpoint stops the game. Ignored hits do not run actions.

| Action | What it does |
| --- | --- |
| **Log Message** | Writes a message to the Output pane, or speaks the message |
| **Debugger Command** | Runs a command at the debugger command prompt |
| **Sound** | Plays a sound |
| **Shell Command** | Runs a program on your Mac (Mac only) |

#### Log Message

Type the message. Select **Log message to console** to write it to the Output
pane, or **Speak message** to hear it. A spoken message is useful when the
game window covers the editor.

You can put these tokens in the message:

| Token | Replaced with |
| --- | --- |
| `@exp@` | The value of the expression `exp` |
| `%B` | The name of the breakpoint |
| `%H` | The number of times that the breakpoint was hit |

For example, the message `Hit %B #%H: health=@health@` writes
`Hit low_health #3: health=-5`.

The expressions use the same language as the condition. If an expression has
an error, the message shows `<error: ...>` in its place, and the other actions
run.

#### Debugger Command

Type one command, the same as you type it at the debugger command prompt in
the Output pane. For example, `bt` writes the call stack, and `p position`
writes a value.

Some commands control what the game does next:

| Command | Result |
| --- | --- |
| `continue` (`c`) | The game continues |
| `next` (`n`) | Step over |
| `step` (`s`) | Step into |
| `finish` | Step out |
| `stop` | Stop the game |

When a command of this type runs, Xogot does not run the actions after it.

For Swift, and for C# on a simulator or a device, Xogot sends each command
that it does not know to LLDB. Thus, you can use LLDB commands such as
`frame variable` or `po self`. See <doc:mac_swift> for the list of commands.

#### Sound

Select a sound in the list. Click the play button to hear it. On the Mac, the
list shows the macOS system sounds. On iPad and iPhone, the list shows sounds
that are included with Xogot.

A sound together with **Automatically continue** tells you that a line runs,
without the need to look at the editor.

#### Shell Command

Type the path of the program, or click **Choose...** to find it. Type the
arguments in the second field. Use quotes for an argument that contains spaces.

The arguments accept the `@exp@`, `%B` and `%H` tokens. Xogot replaces a token
after it separates the arguments. Thus, a value that contains spaces or quotes
stays in one argument.

Select **Wait until done** to make the game wait for the program to finish.
Xogot writes the output of the program to the Output pane. If the program does
not finish in 30 seconds, Xogot stops it. If you do not select **Wait until
done**, the program starts and the game does not wait.

> Warning:
> A shell command runs with your user permissions. Use only programs that you
> trust.

### Options

Select **Automatically continue after evaluating actions** to run the actions
and then continue the game. The game does not stop. Use this option to make a
breakpoint that only logs values or plays a sound.

## Example: log a value without stopping

To see the speed of the player each time that it jumps:

1. Right-click the gutter next to the line that starts the jump.
2. Select **Add Conditional Breakpoint...**.
3. Click **Add Action**, and select **Log Message**.
4. Type `Jump #%H: velocity=@velocity@`.
5. Select **Automatically continue after evaluating actions**.
6. Click **Done**, and run the game.

Each jump writes a line to the Output pane, and the game does not stop.

> Tip:
> In Swift, a breakpoint that has only one **Log Message** action, writes to
> the console, does not use `%H`, and continues automatically, runs fully
> inside LLDB. This is faster, because Xogot does not stop the game for each
> hit.

## How a conditional breakpoint looks

In the gutter and in the Breakpoint Navigator, a breakpoint that has a
condition, an ignore count, an action or the automatic continue option shows a
small white triangle in its tip. A plain breakpoint does not have the triangle.

When you add or remove lines above a breakpoint, the breakpoint moves with its
line. Its condition and actions move with it.

## Where Xogot keeps the options

Xogot keeps the breakpoint lines in the project, the same as before. Xogot
keeps the conditions, ignore counts, actions and names in a different file:
`.godot/editor/xogot_breakpoints.json`.

The `.godot` folder is not usually added to version control. Thus:

- Your conditions and actions are yours. Other people who open the project do
  not get them, and their editor does not run your shell commands.
- The `project.godot` file does not change when you edit a condition.
- The project stays compatible with Godot. Godot on a desktop computer sees a
  plain breakpoint.

If you delete the `.godot` folder, the breakpoints stay, but they become plain
breakpoints.

## See also

- <doc:overview_of_debugging_tools>
- <doc:mac_swift>
- <doc:mac_dotnet>
- <doc:Remote-Debugging>
