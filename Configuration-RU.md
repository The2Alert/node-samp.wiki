[Главная](Home-RU) **▸ Конфигурация**

Конфигурация сервера может быть определена:
<ul>
    <li>По умолчанию: через файл <code>samp-conf.[json|json5|yml|yaml]</code> в корне пакета.</li>
    <li>Явно, используя флаг <code>-c</code> в <code>nodesamp</code>.</li>
</ul>
<p>Файл конфигурации поддерживает три формата: JSON, JSON5 и YAML.</p>
<p>Параметры:</p>
<table>
    <tr>
        <th>Имя</th>
        <th>Тип</th>
        <th>Значение по умолчанию</th>
        <th>Описание</th>
    </tr>
    <tr>
        <td>lanMode</td>
        <td>boolean</td>
        <td>false</td>
        <td>Подключение по локальной сети.</td>
    </tr>
    <tr>
        <td>maxPlayers</td>
        <td>number</td>
        <td>50</td>
        <td>Максимальное количество игроков на сервере.</td>
    </tr>
    <tr>
        <td>announce</td>
        <td>boolean</td>
        <td>false</td>
        <td>Позволяет отображаться серверу в SA-MP мастер-листе (вкладка "Internet").</td>
    </tr>
    <tr>
        <td>query</td>
        <td>boolean</td>
        <td>true</td>
        <td>Позволяет отправлять запросы на сервер. Если это будет отключено, то информация о сервере не будет отображаться в браузере серверов.</td>
    </tr>
    <tr>
        <td>port</td>
        <td>number</td>
        <td>7777</td>
        <td>Порт, который сервер будет использовать для связи, может быть изменён здесь.</td>
    </tr>
    <tr>
        <td>hostName</td>
        <td>string</td>
        <td>SA-MP 0.3 Server</td>
        <td>Это имя, которое будет отображаться в браузере серверов для просмотра другими пользователями.</td>
    </tr>
    <tr>
        <td>webUrl</td>
        <td>string</td>
        <td>www.sa-mp.com</td>
        <td>Это веб-сайт, который люди могут посетить, чтобы получить более подробную информацию о сервере.</td>
    </tr>
    <tr>
        <td>rconPassword</td>
        <td>string</td>
        <td></td>
        <td>Это пароль, используется для администрирования сервером и использования rcon.</td>
    </tr>
    <tr>
        <td>plugins</td>
        <td>{platform: string, path: string}[]</td>
        <td>[]</td>
        <td>Список используемых плагинов.</td>
    </tr>
    <tr>
        <td>pluginsPath</td>
        <td>string</td>
        <td>.</td>
        <td>Путь к папке с плагинами.</td>
    </tr>
    <tr>
        <td>password</td>
        <td>string</td>
        <td></td>
        <td>Блокировка сервера паролем является еще одним вариантом, который доступен для rcon администратора сервера. Вы можете использовать эту функцию, чтобы не допускать нежелательных посетителей на сервер.</td>
    </tr>
    <tr>
        <td>mapName</td>
        <td>string</td>
        <td>San Andreas</td>
        <td>Название карты, которое будет отображаться в браузере серверов.</td>
    </tr>
    <tr>
        <td>language</td>
        <td>string</td>
        <td>English</td>
        <td>Определяет язык, используемый на сервере. Таким образом игроки могут фильтровать серверы по языкам в браузере серверов.</td>
    </tr>
    <tr>
        <td>bind</td>
        <td>string</td>
        <td></td>
        <td>Принуждает сервер запускаться только с определённого IP. Этот IP должен соответствовать IP, назначенному сетевой картой сервера. Это полезно для запуска нескольких серверов на одном порту на одном и том же компьютере.</td>
    </tr>
    <tr>
        <td>rcon</td>
        <td>boolean</td>
        <td>true</td>
        <td>Если задан false, то функция удалённого управления через консоль будет отключена.</td>
    </tr>
</table>
<p>Пример:</p>

```json5
{
    hostName: "Node.js server",
    webUrl: "github.com/dev2alert/node-samp",
    gameModeText: "NodeSamp Starter",
    port: 7777,
    maxPlayers: 1000,
    rconPassword: "qwerty123",
    pluginsPath: "./plugins",
    plugins: [
        {
            platform: "win32",
            path: "./streamer.dll"
        },
        {
            platform: "linux",
            path: "./streamer.so"
        }
    ]
}
```