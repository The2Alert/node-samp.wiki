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