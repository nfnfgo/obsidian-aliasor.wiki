# Execute Command

After adding an alias, you will be able to trigger the command use its alias using *Aliasor:Execute command by alias* command.

First, open the Command Palette, find *Aliasor:Execute command by alias*

![Execute by alias](https://github.com/user-attachments/assets/7bff7f40-6b0a-48f6-85c0-a0e39c33427b)

Then enter the alias you set previously to find the corresponding command:

![Find alias](https://github.com/user-attachments/assets/b3a92f2b-c31a-40ef-aaec-b245e73fb122)

Finally, press `Enter` to execute that command.

# Recommended Workflow

It's **highly recommended to add a hotkey for "Aliasor: Execute command by alias"**, for example you could add `Control + Shift + P` as the hotkey.

Then if you need to execute a command by its alias, you just need to:

1. Press the hotkey you set
2. Enter the alias
3. Execute that command!

> If you are using aliases more frequently then Command Palette itself, you could consider setting `Control + P` as the hotkey of *"Aliasor:Execute command by alias"*

The experience looks like the video below:

https://github.com/user-attachments/assets/129f6fcb-1395-4319-823d-c8e55c77ac5f

# Show Only Callable Commands

![Only show callable](https://github.com/user-attachments/assets/31dc6c5e-3aac-49b1-899c-cfc7ba511560)

By enabling option shown above, Aliasor will now check and only show an alias and its corresponding command when you selecting aliases using *"Aliasor: Execute command by alias"*

More specifically, commands will be hidden if:

- It's not available in this vault *(probability because that command is from a plugin that you haven't install or enable in this vault)*
- The command itself return `false` in this checking callback function. Read [Obsidian Documentations](https://docs.obsidian.md/Reference/TypeScript+API/Command) to learn more. *(E.g. Insert table will be hidden when there is no active markdown file view in current workspace)*