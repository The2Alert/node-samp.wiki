[Главная](Home-RU) **▸ AMX API**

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
                    <li><code>i</code> - Целое число.</li>
                    <li><code>f</code> - Число с плавающей точкой.</li>
                    <li><code>s</code> - Строка.</li>
                    <li><code>a</code> - Массив целых чисел.</li>
                    <li><code>v</code> - Массив чисел с плавающей точкой.</li>
                    <li><code>I</code> - Ссылка на целое число.</li>
                    <li><code>F</code> - Ссылка на число с плавающей точкой.</li>
                    <li><code>S</code> - Ссылка на строку.</li>
                    <li><code>A</code> - Ссылка на массив целых чисел.</li>
                    <li><code>V</code> - Ссылка на массив чисел с плавающей точкой.</li>
                </ul>
            </li>
        </ul>
    </li>
</ol>