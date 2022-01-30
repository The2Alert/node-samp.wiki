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

<h2>Обработчики событий контекста</h2>
<p>Пример:</p>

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

<p>Где <code>handleContextCreate</code> - обработчик создания контекста, <code>handleContextDestroy</code> - обработчик уничтожения контекста.</p>

<h2>Замороженные контексты</h2>
<p><b>Замороженный контекст</b> - это контекст, у которого не вызываются события.</p>
<p>Заморозка распространяется на дочерние контексты.</p>
<p>Есть 2 способа заморозить контекст:</p>
<h3>1 Способ</h3>
<p>Использовать предоставляемую функциональность:</p>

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

<p>Где <code>freeze</code> - это метод, который замораживает контекст.</p>
<p>Чтобы разморозить контекст, используйте метод <code>unfreeze</code>.</p>
<p>Вывод будет пустым.</p>
<h3>2 Способ</h3>
<p>Переопределение метода проверяющего, замороженный ли контекст:</p>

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

<p>Где <code>isFrozen</code> - это метод, проверяющий заморожен ли контекст.</p>
<p>Вывод будет пустым.</p>
<p>Чтобы проверить, заморожен ли контекст и его родители, используйте метод <code>isFrozenStrict</code>.</p>

<h2>Цикл событий контекста</h2>
<p>В контексте доступны 6 методов цикла событий <code>setTimeout</code>, <code>clearTimeout</code>, <code>setInterval</code>, <code>clearInterval</code>, <code>setImmediate</code> и <code>clearImmediate</code>.</p>
<p>Отличия от обычного цикла событий:</p>
<ul>
    <li><b>Не выполняется</b>, когда контекст замороженный.</li>
    <li><b>Очищается</b>, когда контекст уничтожается.</li>
</ul>
<p><b>Это является дополнительным функционалом для контекстов!</b></p>
<p>Пример:</p>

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