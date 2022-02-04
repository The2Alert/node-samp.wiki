[Home](Home) **▸** [Context API](Context-API) **▸ Game mode**

<p>In the context of the game mode, all SA-MP callback functions are available.</p>

<h2>Creating factory</h2>
<p>Example:</p>

```typescript
// index.ts
import {GameMode} from "@sa-mp/core";
import {Mode} from "./mode.gctx";

GameMode.Factory.create(Mode);
```

<h2>Factory parameters</h2>
<p>The factory has one parameter and this is a list of extensions, which is passed by the second argument when creating.</p>

<h2>Creating context</h2>
<p>Example:</p>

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

<h2>Creating service</h2>
<p>Example:</p>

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