[Главная](Home-RU) **▸ Группы**

<h2>Определение</h2>
<p><b>Группа</b> - это массив, который позволяет группировать Object, TextDraw и многие другие элементы.</p>
<p>Группа имеет функции <code>create</code>, <code>destroy</code>, <code>show</code> и <code>hide</code>, благодаря которым можно выполнять действия над элементами.</p>

<h2>Пример</h2>

Создание и показ TextDraw:
```typescript
import {GameMode, Group, Player, TextDraw} from "@sa-mp/core";

const textdraws: Group<TextDraw> = new Group(
    new TextDraw({text: "Text #1!", x: 300, y: 100, color: 0xf2630aAA}),
    new TextDraw({text: "Text #2!", x: 300, y: 150, color: 0xf2630aAA}),
    new TextDraw({text: "Text #3!", x: 300, y: 200, color: 0xf2630aAA}),
    new TextDraw({text: "Text #4!", x: 300, y: 250, color: 0xf2630aAA}),
    new TextDraw({text: "Text #5!", x: 300, y: 300, color: 0xf2630aAA})
);

GameMode.on("init", () => textdraws.create());

Player.on("connect", (player) => textdraws.show(player));
```