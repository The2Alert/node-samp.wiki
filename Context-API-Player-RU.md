[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Игрок**

<p>В контексте игрока доступны все функции обратного вызова, которые касаются игрока SA-MP.</p>
<h2>Создание фабрики</h2>
<p>Пример:</p>

```typescript
// index.ts
import {Player} from "@sa-mp/core";
import {ModePlayer} from "./mode.pctx";

Player.Factory.create(ModePlayer);
```

<h2>Создание фабрики с привязыванием фабрики игрового режима</h2>
<p>Пример:</p>

```typescript
// index.ts
import {GameMode, Player} from "@sa-mp/core";
import {Mode} from "./mode.gctx";
import {ModePlayer} from "./mode.pctx";

const gamemodeFactory = GameMode.Factory.create(Mode);
Player.Factory.create(ModePlayer, {gamemodeFactory});
```

<p>Привязывание необходимо для того, чтобы была возможность импортировать контекст игрового режима в контексте игрока.</p>
<h2>Параметры фабрики</h2>
<p>Параметры передаются вторым аргументом при создании фабрики.</p>
<table>
    <tr>
        <th>Имя</th>
        <th>Тип</th>
        <th>Описание</th>
    </tr>
    <tr>
        <td>gamemodeFactory</td>
        <td>GameMode.Factory</td>
        <td>Привязывание фабрики игрового режима.</td>
    </tr>
    <tr>
        <td>extensions</td>
        <td>(typeof Player.Extension)[]</td>
        <td>Список расширений фабрики.</td>
    </tr>
    <tr>
        <td>commands</td>
        <td>boolean</td>
        <td>Использовать ли команды.</td>
    </tr>
    <tr>
        <td>keys</td>
        <td>boolean</td>
        <td>Использовать ли обработчики событий клавиатуры.</td>
    </tr>
    <tr>
        <td>dialogs</td>
        <td>boolean</td>
        <td>Использовать ли обработчики событий ответов с диалогов.</td>
    </tr>
</table>
<h2>Создание контекста</h2>
<p>Пример:</p>

```typescript
// mode.pctx.ts
import {Player} from "@sa-mp/core";
import {Context, Import, ImportService} from "@sa-mp/decorators";
import {Mode} from "./mode.gctx";
import {ModePlayerService} from "./mode.psv";

@Context({
    services: [ModePlayerService]
})
export class ModePlayer extends Player.Context {
    @Import()
    public readonly mode: Mode;

    @ImportService()
    public readonly modeService: ModePlayerService;

    public onConnect(): void {
        this.send(`Hello, ${this}!`);
        this.send(`7 - 5 = ${this.mode.minus(7, 5)};`);
        this.send(`3 + 4 = ${this.modeService.sum(3, 4)};`);
    }
}
```

<h2>Создание сервиса</h2>
<p>Пример:</p>

```typescript
// mode.psv.ts
import {Player} from "@sa-mp/core";
import {Service} from "@sa-mp/decorators";

@Service()
export class ModePlayerService extends Player.Service {
    public sum(a: number, b: number): number {
        return a + b;
    }
}
```