[Home](Home) **▸** [Context API](Context-API) **▸ Contexts**

<h2>Definition</h2>
<p><b>Context</b> is a class whose instance is created when initializing something (for example: when connecting a player).</p>

<h2>Child contexts</h2>
<p>A context can consist of child contexts:</p>

```typescript
// index.ts
import {GameMode} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";

@Context([A, B])
export class Mode extends GameMode.Context {
    public onInit(): void {
        console.log("[Mode] Init!");
    }
}

// a.gtx.ts
import {GameMode} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";

@Context()
export class A extends GameMode.Context {
    public onInit(): void {
        console.log("[Mode][A] Init!");
    }
}

// b.gtx.ts
import {GameMode} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";

@Context()
export class B extends GameMode.Context {
    public onInit(): void {
        console.log("[Mode][B] Init!");
    }
}
```

<p>Output:</p>

```
[Mode] Init!
[Mode][A] Init!
[Mode][B] Init!
```

<h2>Importing contexts</h2>
<p><b>Importing a context</b> is getting an instance of a context.</p>
<p>Import between contexts:</p>

```typescript
// mode.gctx.ts
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";

@Context([A, B])
export class Mode extends GameMode.Context {
    @Import(() => A)
    public readonly a: A;

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 3 = ${this.a.plus(2, 3)};`);
    }

    public multi(a: number, b: number): number {
        return a * b;
    }
}

// a.gtx.ts
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {B} from "./b.gtx";

@Context()
export class A extends GameMode.Context {
    @Import(() => B)
    public readonly b: B;

    public onInit(): void {
        console.log("[Mode][A] Init!");
        console.log(`[Mode][A] 12 - 7 = ${this.b.minus(12, 7)};`);
    }

    public plus(a: number, b: number): number {
        return a + b;
    }
}

// b.gtx.ts
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {Mode} from "./mode.gctx";

@Context()
export class B extends GameMode.Context {
    @Import(() => Mode)
    public readonly mode: Mode;

    public onInit(): void {
        console.log("[Mode][B] Init!");
        console.log(`[Mode][B] 3 * 4 = ${this.mode.multi(3, 4)};`);
    }

    public minus(a: number, b: number): number {
        return a - b;
    }
}
```

<p>Output:</p>

```
[Mode] Init!
[Mode] 2 + 3 = 5;
[Mode][B] Init!
[Mode][B] 3 * 4 = 12;
[Mode][A] Init!
[Mode][A] 12 - 7 = 5;
```

<p>Import is possible without passing arguments <code>() => A</code>:</p>
<p>Make sure that the compilation flag <code>"emitDecoratorMetadata": true</code> is enabled!</p>

```typescript
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";

@Context([A, B])
export class Mode extends GameMode.Context {
    @Import()
    public readonly a: A;

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 3 = ${this.a.plus(2, 3)};`);
    }

    public multi(a: number, b: number): number {
        return a * b;
    }
}
```

<h2>Context event handlers</h2>
<p>Example:</p>

```typescript
import {GameMode} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";

@Context()
export class Mode extends GameMode.Context {
    public handleContextCreate(): void {
        super.handleContextCreate();
        console.log("handleContextCreate");
    }

    public handleContextDestroy(): void {
        super.handleContextDestroy();
        console.log("handleContextDestroy");
    }
}
```

<p>Where <code>handleContextCreate</code> is a context creation handler, <code>handleContextDestroy</code> is a context destruction handler.</p>

<h2>Frozen contexts</h2>
<p><b>Frozen context</b> is a context that does not trigger events.</p>
<p>The freeze extends to child contexts.</p>
<p>There are 2 ways to freeze the context:</p>
<h3>1 way</h3>
<p>Use the provided functionality:</p>

```typescript
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";

@Context([A, B])
export class Mode extends GameMode.Context {
    @Import()
    public readonly a: A;

    public handleContextCreate(): void {
        super.handleContextCreate();
        this.freeze();
    }

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 3 = ${this.a.plus(2, 3)};`);
    }

    public multi(a: number, b: number): number {
        return a * b;
    }
}
```

<p>Where <code>freeze</code> is the method that freezes the context.</p>
<p>To unfreeze the context, use the <code>unfreeze</code> method.</p>
<p>The output will be empty.</p>
<h3>2 way</h3>
<p>Overriding the method that checks whether the context is frozen:</p>

```typescript
import {GameMode} from "@sa-mp/core";
import {Context, Import} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";

@Context([A, B])
export class Mode extends GameMode.Context {
    @Import()
    public readonly a: A;

    public isFrozen(): boolean {
        return true;
    }

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 3 = ${this.a.plus(2, 3)};`);
    }

    public multi(a: number, b: number): number {
        return a * b;
    }
}
```

<p>Where <code>isFrozen</code> is a method that checks whether the context is frozen.</p>
<p>The output will be empty.</p>
<p>To check if the context and its parents are frozen, use the <code>isFrozenStrict</code> method.</p>

<h2>Context event loop</h2>
<p>There are 6 event loop methods available in the context <code>setTimeout</code>, <code>clearTimeout</code>, <code>setInterval</code>, <code>clearInterval</code>, <code>setImmediate</code> and <code>clearImmediate</code>.</p>
<p>Differences from the usual event loop:</p>
<ul>
    <li><b>Not executed</b> when the context is frozen.</li>
    <li><b>Cleared</b> when the context is destroyed.</li>
</ul>
<p><b>This is an additional functionality for contexts!</b></p>
<p>Example:</p>

```typescript
import {GameMode, Rcon} from "@sa-mp/core";
import {Context} from "@sa-mp/decorators";

@Context()
export class Mode extends GameMode.Context {
    public handleContextCreate(): void {
        super.handleContextCreate();
        console.log("[Mode] handleContextCreate");
    }

    public handleContextDestroy(): void {
        console.log("[Mode] handleContextDestroy");
        super.handleContextDestroy();
    }

    public onInit(): void {
        console.log("[Mode] Init!");
        this.setInterval(() => console.log("[Mode] 1s"), 1000);
        this.setTimeout(() => Rcon.send("exit"), 3000);
    }

    public onExit(): void {
        console.log("[Mode] Exit!");
    }
}
```