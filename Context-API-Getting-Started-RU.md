[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Начало работы**

<h2>Определение</h2>
<p><b>Контекст</b> - это класс, экземпляр которого создаётся при инициализации чего-либо (например: при подключении игрока).</p>
<p><b>Фабрика</b> - это класс, который позволяет управлять контекстами.</p>

<h2>Пример</h2>
<p>Создание контекста игрового режима:</p>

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