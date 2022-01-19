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
</table>
<p>Пример:</p>

```json5
{
    hostName: "Node.js server",
    webUrl: "github.com/dev2alert/node-samp",
    gameModeText: "NodeSamp Starter",
    port: 7777,
    maxPlayers: 1000,
    rconPassword: "qwerty123"
}
```