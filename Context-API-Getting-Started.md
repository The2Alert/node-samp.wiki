[Home](Home) **▸** [Context API](Context-API) **▸ Getting started**

<h2>Definition</h2>
<p><b>Context</b> is a class whose instance is created when initializing something (for example: when connecting a player).</p>
<p><b>Factory</b> is a class that allows you to manage contexts.</p>

<h2>Example</h2>
<p>Creating game mode context:</p>

```typescript
// index.ts
import {GameMode} from "@sa-mp/core";
import {Mode} from "./mode.gctx";

GameMode.Factory.create(Mode);

// mode.gctx
import {GameMode} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";

@Context()
export class Mode extends GameMode.Context {
    public onInit(): void {
        console.log("[Mode] Init!");
    }
}
```