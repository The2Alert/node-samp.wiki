[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Начало работы**

<h2>Определение</h2>
<p><b>Контекст</b> - это класс, экземпляр которого создаётся при инициализации чего-либо (например: при подключении игрока).</p>

<h2>Дочерние контексты</h2>
<p>Контекст может состоять из дочерних контекстов:</p>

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

<p>Вывод:</p>

```
[Mode] Init!
[Mode][A] Init!
[Mode][B] Init!
```

<h2>Импорт контекстов</h2>
<p><b>Импорт контекста</b> - это получение экземпляра контекста.</p>
<p>Импорт между контекстами:</p>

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

<p>Вывод:</p>

```
[Mode] Init!
[Mode] 2 + 3 = 5;
[Mode][B] Init!
[Mode][B] 3 * 4 = 12;
[Mode][A] Init!
[Mode][A] 12 - 7 = 5;
```

<p>Импорт возможен без передачи аргументов <code>() => A</code>:</p>
<p>Убедитесь, что включён флаг компиляции <code>"emitDecoratorMetadata": true</code>!</p>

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