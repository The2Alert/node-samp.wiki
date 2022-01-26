[Главная](Home-RU) **▸ Команды игрока**

Прежде чем начать создавать команды, необходимо инициализировать их работу:
```typescript
Player.command.init();
```

Создание команды:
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
<p>Где <code>veh</code> - это имя команды, <code>nnn</code> - типы параметров.<br />А третьим аргументом принимается обработчик команды.</p>

Типы параметров:
<ul>
    <li><code>b</code> - Булевой. 0 или 1.</li>
    <li><code>i</code> - Целое число. Например: 89.</li>
    <li><code>f</code> - Число с плавающей запятой. Например: 1,23 или 1.23.</li>
    <li><code>n</code> - Любое число. Например: 89, 1.23.</li>
    <li><code>s</code> - Строка. Например: Hello, world!</li>
    <li><code>w</code> - Слово. Например: Hello.</li>
</ul>

Создание альтернативного имени команде:
```typescript
Player.command.alt("veh", "vehicle");
```
<p>Где <code>veh</code> - имя команды, которой создается альтернативное имя, а <code>vehicle</code> - это альтернативное имя команды.</p>

Событие, если команда введена некорректно:
```typescript
Player.on("command-invalid", (player) => {
    player.send("[Error]{FFFFFF} Command invalid.", 0xe04010AA);
    player.retval = 1;
});
```

Событие, если команды не существует:
```typescript
Player.on("command-not-found", (player, name) => {
    player.send(`[Error]{FFFFFF} Command {dbce12}${name}{FFFFFF} not found.`, 0xe04010AA);
    player.retval = 1;
});
```

Событие, если не соответствует типизация параметров команды:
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

Указание описания и имён параметров команды:
```typescript
Player.command.desc("veh", "Create vehicle.");
Player.command("veh", [["n", "model"], ["n", "color1"], ["n", "color2"]], (player, model: number, color1: number, color2: number) => {
    /* <...> */
});
```

Перегрузка команды:
```typescript
Player.command("health", "", (player) => {
    player.health = 100;
});
Player.command("health", [["n", "health"]], (player, health: number) => {
    player.health = health;
});
```