[Главная](Home-RU) **▸** [Context API](Context-API-RU) **▸ Игрок**

<p>В контексте игрока доступны все функции обратного вызова, которые касаются игрока SA-MP.</p>
<p>Команды, обработчики событий клавиатуры и обработчики событий ответов с диалогов не будут выполняться, когда контекст заморожен.</p>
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

<h2>Создание команды</h2>
<p>Пример:</p>

```typescript
// mode.pctx.ts
import {CommandList, Player} from "@sa-mp/core";
import {Alt, Command, Context, Param, ParamInt, ParamNumber, ParamString} from "@sa-mp/decorators";

@Context()
export class ModePlayer extends Player.Context {
    @Command("spawn", "Spawn.")
    @Alt("s", "sn")
    public spawnPlayer(): void {
        this.spawn();
    }

    @Command("pos", "Set position.")
    @Alt("p")
    public setPosition(@ParamNumber("x") x: number, @Param("y") y: number, @Param("z") z: number): void {
        this.pos = {x, y, z};
    }

    @Command("weather", "Set weather.")
    public setWeather(@ParamInt("weather") weather: number): void {
        this.weather = weather;
    }

    @Command("send", "Send message.")
    public sendMessage(@ParamString("message") message: string): void {
        this.sendToAll(message);
    }

    public onCommandInvalid(): boolean {
        this.send("[Error]{FFFFFF} Command invalid.", 0xe04010AA);
        return true;
    }

    public onCommandNotFound(name: string): boolean {
        this.send(`[Error]{FFFFFF} Command {dbce12}${name}{FFFFFF} not found.`, 0xe04010AA);
        return true;
    }

    public onCommandParamsMismatch(cmdList: CommandList): boolean {
        if(cmdList.desc) {
            this.send(cmdList.desc, 0xdbdbdbAA);
            this.send();
        }
        for(const cmd of cmdList)
            this.send(`{b3afaf}/${cmd.name} {dbce12}${cmd.params.map(({name, type}) => `<${name}: ${Player.command.paramTypeNames[type]}>`).join(" ")}`);
        return true;
    }
}
```

<h2>Создание обработчиков событий клавиатуры</h2>
<p>Пример:</p>

```typescript
// mode.pctx.ts
import {Keys, Player} from "@sa-mp/core";
import {Context, Key} from "@sa-mp/decorators";

@Context()
export class ModePlayer extends Player.Context {
    @Key(Keys.YES)
    public handleYes(): void {
        this.send("[Y]", 0xfcba03AA);
    }

    @Key(Keys.NO)
    public handleNo(): void {
        this.send("[N]", 0xfcba03AA);
    }
}
```

<h2>Создание обработчиков событий ответов с диалогов</h2>
<p>Пример:</p>

```typescript
// mode.pctx.ts
import {Dialog, DialogResponse, DialogStyles, Player} from "@sa-mp/core";
import {Context, DialogRes} from "@sa-mp/decorators";

@Context()
export class ModePlayer extends Player.Context {
    public static readonly genderDialog = new Dialog({
        style: DialogStyles.MSGBOX,
        caption: "Gender",
        info: " ",
        buttons: ["Male", "Female"]
    });

    public static readonly ageDialog = new Dialog({
        style: DialogStyles.INPUT,
        caption: "Age",
        info: " ",
        buttons: ["Ok"]
    });

    public static readonly passwordDialog = new Dialog({
        style: DialogStyles.PASSWORD,
        caption: "Password",
        info: " ",
        buttons: ["Ok"]
    });

    public static readonly infoDialog = new Dialog({
        style: DialogStyles.MSGBOX,
        caption: "Info",
        info: " ",
        buttons: ["Ok"]
    });

    public gender: boolean;
    public age: number;
    public password: string;

    public onConnect(): void {
        this.dialog(ModePlayer.genderDialog);
    }

    @DialogRes(ModePlayer.genderDialog)
    public handleGender({response}: DialogResponse): void {
        this.gender = response;
        this.dialog(ModePlayer.ageDialog);
    }

    @DialogRes(ModePlayer.ageDialog)
    public handleAge({inputText}: DialogResponse): void {
        this.age = Number(inputText);
        this.dialog(ModePlayer.passwordDialog);
    }

    @DialogRes(ModePlayer.passwordDialog)
    public handlePassword({inputText}: DialogResponse): void {
        this.password = inputText;
        let info: string = `Gender: ${this.gender ? "Male" : "Female"}.\n`;
        info += `Age: ${this.age}.\n`;
        info += `Password: ${this.password}.`;
        ModePlayer.infoDialog.info = info;
        this.dialog(ModePlayer.infoDialog);
    }
}
```