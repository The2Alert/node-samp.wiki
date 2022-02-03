[Home](Home) **▸ Player commands**

Before you start creating commands, you need to initialize their work:
```typescript
Player.command.init();
```

Creating command:
```typescript
Player.command("veh", "nnn", (player, model: number, color1: number, color2: number) => {
    const {x, y, z}: Position = player.pos;
    const rotation: number = player.angle;
    const vehicle: Vehicle = Vehicle.create({x, y, z, model, colors: [color1, color2], rotation});
    if(player.isInAnyVehicle())
        player.vehicle.destroy();
    player.put(vehicle);
});
```
<p>Where <code>veh</code> is the command name, <code>nnn</code> are parameter types.<br />And the third argument is the command handler.</p>

Types of parameters:
<ul>
    <li><code>b</code> - Boolean. 0 or 1.</li>
    <li><code>i</code> - Integer. Example: 89.</li>
    <li><code>f</code> - Float. Example: 1,23 or 1.23.</li>
    <li><code>n</code> - Any number. Example: 89, 1.23.</li>
    <li><code>s</code> - String. Example: Hello, world!</li>
    <li><code>w</code> - Word. Example: Hello.</li>
</ul>

Creating an alternative name for the command:
```typescript
Player.command.alt("veh", "vehicle");
```
<p>Where <code>veh</code> is the name of the command to create an alternative name for, and <code>vehicle</code> is the alternative name of the command.</p>

Event if the command is entered incorrectly:
```typescript
Player.on("command-invalid", (player) => {
    player.send("[Error]{FFFFFF} Command invalid.", 0xe04010AA);
    player.retval = 1;
});
```

Event if the command does not exist:
```typescript
Player.on("command-not-found", (player, name) => {
    player.send(`[Error]{FFFFFF} Command {dbce12}${name}{FFFFFF} not found.`, 0xe04010AA);
    player.retval = 1;
});
```

Event if the typing of the command parameters does not match:
```typescript
Player.on("command-params-mismatch", (player, cmdList) => {
    if(cmdList.desc) {
        player.send(cmdList.desc, 0xdbdbdbAA);
        player.send();
    }
    for(const cmd of cmdList)
        player.send(`{b3afaf}/${cmd.name} {dbce12}${cmd.params.map(({name, type}) => `<${name}: ${Player.command.paramTypeNames[type]}>`).join(" ")}`);
    player.retval = 1;
});
```

Specifying the description and names of the command parameters:
```typescript
Player.command.desc("veh", "Create vehicle.");
Player.command("veh", [["n", "model"], ["n", "color1"], ["n", "color2"]], (player, model: number, color1: number, color2: number) => {
    /* <...> */
});
```

Overloading the command:
```typescript
Player.command("health", "", (player) => {
    player.health = 100;
});
Player.command("health", [["n", "health"]], (player, health: number) => {
    player.health = health;
});
```