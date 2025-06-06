# Code Structures

This plugin has split its functionality into several modules to keep the code organized and maintainable. Below is a diagram that illustrates the structure of the plugin and its modules.

```mermaid
flowchart TD
    A["AliasorModule"] --> n1["SettingsModule"] & n2["CommandsModule"] & n3["Other Modules..."]
    n4["AliasorPlugin"] -- keep a list of modules --> A
    n4@{ shape: rect}
```

All modules are inherited from `AliasorModule` class located in the `modules` directory. Also, each module is responsible for a specific part of the plugin's functionality, such as settings management, command handling, i18n etc.

```typescript
export abstract class AliasorModule {
    protected p: AliasorPlugin;
    protected a: AppAPI;

    constructor(protected plugin: AliasorPlugin) {
        this.p = plugin;
        this.a = plugin.app as AppAPI;
    }

    // other code
}
```

Note that the module is keeping a reference to the main plugin instance (`AliasorPlugin`) and the app API (`App`). This allows modules to access shared resources and functionalities provided by the plugin and the app.

# Module Initialization

Modules should NOT do any initialization in their constructors. Instead, they should implement the `onload()` method which will be called by the main plugin instance during the plugin's initialization phase.

You could do something like register commands or perform any other setup in the module's `onload()` method:

```typescript
export class SettingsModule extends AliasorModule {
    public onload() {
        registerCommands();
        otherSetupTasks();
    }
}
```

```mermaid
flowchart TD
    A["AliasorPlugin"] --> F["AliasorModule"]
    A -.calls.-> B
    F --> G["constructor()"]
    G -."Don't do this".-> C
    F --> B["onload()"]
    B --> C["Register commands"]
    B --> D["Other setup tasks"]
    B --> E["..."]
```

# Use Methods Provided By Other Modules

It's also possible for one module to use methods provided by another module. For example, the `SettingsModule` can use methods from the `CommandsModule` to check if a command exists in current Obsidian vault:

```mermaid
flowchart TD
    A["SettingsModule"] --this.p--> B[AliasorPlugin] --.modules.commands--> C["CommandsModule"]
    A -."Don't do this".-> C
```

As the diagram shows above, one module should access another module through the main plugin instance (`AliasorPlugin`) by using `this.p.modules.<moduleName>` instead of accessing it directly _(like importing the module)_.
