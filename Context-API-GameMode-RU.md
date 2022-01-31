[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Игровой режим**

<p>В контексте игрового режима доступны все функции обратного вызова SA-MP.</p>

<h2>Создание фабрики</h2>
<p>Пример:</p>

```typescript
// index.ts
import {GameMode} from "@sa-mp/core";
import {Mode} from "./mode.gctx";

GameMode.Factory.create(Mode);
```

<h2>Параметры фабрики</h2>
<p>Фабрика имеет один параметр и это список расширений, который передаётся вторым аргументом при создании.</p>

<h2>Создание контекста</h2>
<p>Пример:</p>

```typescript
// mode.gctx.ts
import {GameMode, Player} from "@sa-mp/core";
import {Context, ImportService} from "@sa-mp/decorators";
import {ModeService} from "./mode.gsv";

@Context({
    services: [ModeService]
})
export class Mode extends GameMode.Context {
    @ImportService()
    public readonly modeService: ModeService;

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 4 = ${this.modeService.plus(2, 4)};`);
    }

    public onExit(): void {
        console.log("[Mode] Exit!");
    }

    public onPlayerConnect(player: Player): boolean {
        player.send(`Hello, ${player}!`);
        return true;
    }
}
```

<h2>Создание сервиса</h2>
<p>Пример:</p>

```typescript
// mode.gsv.ts
import {GameMode} from "@sa-mp/core";
import {Service} from "@sa-mp/decorators";

@Service()
export class ModeService extends GameMode.Service {
    public plus(a: number, b: number): number {
        return a + b;
    }
}
```