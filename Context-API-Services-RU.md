[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Сервисы**

<h2>Определение</h2>
<p><b>Сервис</b> - это класс, который содержит в себе логику для контекста.</p>
<p>Сервис аналогичен контекстам, за исключением того, что у него не выполняются события и он не может быть замороженным.</p>

<h2>Создание сервиса</h2>
<p>Пример:</p>

```typescript
// mode.gsv.ts
import {GameMode} from "@sa-mp/core";
import {Service} from "@sa-mp/decorators";

@Service()
export class ModeService extends GameMode.Service {
    public divide(a: number, b: number): number {
        return a / b;
    }
}
```

<h2>Использование сервиса в контексте</h2>
<p>Убедитесь, что включён флаг компиляции <code>"emitDecoratorMetadata": true</code>, без этого флага вам придётся передавать аргументом класс!</p>
<p>Пример:</p>

```typescript
import {GameMode} from "@sa-mp/core";
import {Context, Import, ImportService} from "@sa-mp/decorators";
import {A} from "./a.gtx";
import {B} from "./b.gtx";
import {ModeService} from "./mode.gsv";

@Context({
    children: [A, B],
    services: [ModeService]
})
export class Mode extends GameMode.Context {
    @Import()
    public readonly a: A;

    @ImportService()
    public readonly modeService: ModeService;

    public onInit(): void {
        console.log("[Mode] Init!");
        console.log(`[Mode] 2 + 3 = ${this.a.plus(2, 3)};`);
        console.log(`[Mode] 12 / 4 = ${this.modeService.divide(12, 4)};`);
    }

    public multi(a: number, b: number): number {
        return a * b;
    }
}
```