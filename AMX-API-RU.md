[Главная](Home-RU) **▸ AMX API**

<h2>Определение</h2>
<p><b>AMX</b> - Pawn Abstract Machine (for the Pawn language).</p>
<h2>Функции</h2>
<ol>
    <li>
        <code>amx.callNative(name: string, paramTypes: string, ...params: (number | string | number[])[]): {retval: number} & Array&lt;number | string | number[]&gt;</code><br />
        <p>Вызывает нативную функцию.</p>
        <b>Аргументы:</b>
        <ul>
            <li><code>name</code> - имя функции.</li>
            <li>
                <code>paramTypes</code> - типы параметров функции.<br />
                Типы параметров:
                <ul>
                    <li><code>i</code> - целое число.</li>
                    <li><code>f</code> - число с плавающей точкой.</li>
                    <li><code>s</code> - строка.</li>
                    <li><code>a</code> - массив целых чисел.</li>
                    <li><code>v</code> - массив чисел с плавающей точкой.</li>
                    <li><code>I</code> - ссылка на целое число.</li>
                    <li><code>F</code> - ссылка на число с плавающей точкой.</li>
                    <li><code>S</code> - ссылка на строку.</li>
                    <li><code>A</code> - ссылка на массив целых чисел.</li>
                    <li><code>V</code> - ссылка на массив чисел с плавающей точкой.</li>
                </ul>
            </li>
            <li><code>...params</code> - значения параметров функции.</li>
        </ul>
        <p>
            <b>Возвращаемое значение:</b>
            <br />
            Возвращаемое <code>retval</code> и ссылочные значения.
        </p>
        <br />
    </li>
    <li>
        <code>amx.callNativeInFloat(name: string, paramTypes: string, ...params: (number | string | number[])[]): {retval: number} & Array&lt;number | string | number[]&gt;</code><br />
        <p>Аналогичено функции <code>callNative</code>, за исключением того, что возвращается число с плавающей точкой.</p>
        <br />
    </li>
    <li>
        <code>amx.onPublicCall(eventName: string, paramTypes: string, callback: (...params: (number | string | number[])[]) => number | void): {paramTypes: string, callback: Function}</code><br />
        <p>Регистрирует слушателя публичной функции.</p>
        <b>Аргументы:</b>
        <ul>
            <li><code>eventName</code> - имя публичной функции.</li>
            <li>
                <code>paramTypes</code> - типы параметров функции.<br />
                Типы параметров:
                <ul>
                    <li><code>i</code> - целое число.</li>
                    <li><code>f</code> - число с плавающей точкой.</li>
                    <li><code>s</code> - строка.</li>
                    <li><code>a</code> - массив целых чисел.</li>
                    <li><code>v</code> - массив чисел с плавающей точкой.</li>
                </ul>
            </li>
            <li><code>callback</code> - функция, которая вызывается, когда вызывается публичная функция.</li>
        </ul>
        <p>
            <b>Возвращаемое значение:</b>
            <br />
            Возвращается слушатель.
        </p>
        <br />
    </li>
    <li>
        <code>amx.removePublic(eventName: string): boolean</code><br />
        <p>Удаляет слушателей публичных функций.</p>
        <b>Аргументы:</b>
        <ul>
            <li><code>eventName</code> - имя публичной функции.</li>
        </ul>
        <p>
            <b>Возвращаемое значение:</b>
            <br />
            Возвращается <code>true</code>, если слушатели были удалены, иначе <code>false</code>.
        </p>
        <br />
    </li>
</ol>
<h2>Примеры:</h2>
<p>Вызов нативной функции:</p>

```typescript
import * as amx from "@sa-mp/amx";

amx.callNative("SendRconCommand", "s", "cmdlist");
```

<p>Создание слушателя публичной функции:</p>

```typescript
import * as amx from "@sa-mp/amx";

amx.onPublicCall("OnGameModeInit", "", () => {
    console.log("Init!");
});

amx.onPublicCall("OnPlayerConnect", "i", (playerid) => {
    const [name] = amx.callNative("GetPlayerName", "iSi", playerid, 24, 24);
    amx.callNative("SendClientMessage", "iis", playerid, 0xe6b710AA, `Hello, ${name}[${playerid}]!`);
});
```