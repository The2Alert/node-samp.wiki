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
        <td>({platform: string, path: string} | string)[]</td>
        <td>[]</td>
        <td>Список используемых плагинов.</td>
    </tr>
    <tr>
        <td>pluginsPath</td>
        <td>string</td>
        <td>./plugins</td>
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
    <tr>
        <td>maxNpc</td>
        <td>number</td>
        <td>0</td>
        <td>Максимальное количество NPC (ботов), которые могут присоединиться к вашему серверу.</td>
    </tr>
    <tr>
        <td>onfootRate</td>
        <td>number</td>
        <td>40</td>
        <td>Минимальное время в миллисекундах, через которое клиент будет обновлять сервер с новыми данными во время бега/ходьбы.</td>
    </tr>
    <tr>
        <td>incarRate</td>
        <td>number</td>
        <td>40</td>
        <td>Минимальное время в миллисекундах, через которое клиент будет обновлять сервер с новыми данными во время нахождения в транспорте.</td>
    </tr>
    <tr>
        <td>weaponRate</td>
        <td>number</td>
        <td>40</td>
        <td>Минимальное время в миллисекундах, через которое клиент будет обновлять сервер с новыми данными во время стрельбы из оружия.</td>
    </tr>
    <tr>
        <td>streamDistance</td>
        <td>number</td>
        <td>300</td>
        <td>Расстояние по осям X, Y плоскостей, на котором объекты сервера будут отображаться для подключенных игроков.</td>
    </tr>
    <tr>
        <td>streamRate</td>
        <td>number</td>
        <td>1000</td>
        <td>Число миллисекунд, которое должно пройти до того, как сервер вновь обновит данные потоковой передачи для каждого игрока.</td>
    </tr>
    <tr>
        <td>timeStamp</td>
        <td>boolean</td>
        <td>true</td>
        <td>Включение/Отключение пометки времени.</td>
    </tr>
    <tr>
        <td>logQueries</td>
        <td>boolean</td>
        <td>false</td>
        <td>Это регистрирует все запросы, отправленные игроками на сервер, что значительно полезно во время DDoS атак.</td>
    </tr>
    <tr>
        <td>logTimeFormat</td>
        <td>string</td>
        <td>[%H:%M:%S]</td>
        <td>Позволяет настроить формат временной метки (timestamp).</td>
    </tr>
    <tr>
        <td>output</td>
        <td>boolean</td>
        <td>false</td>
        <td>Включение/Отключение дублирования сообщений лога (например, напечатанного с print/printf из режимов игры или logprintf из плагинов) в консоли сервера.</td>
    </tr>
    <tr>
        <td>gameModeText</td>
        <td>string</td>
        <td>Unknown</td>
        <td>Установить текст режима игры.</td>
    </tr>
    <tr>
        <td>chatLogging</td>
        <td>boolean</td>
        <td>true</td>
        <td>Включение/отключение логирования игрового чата. Полезно отключить для предотвращения увеличения размера логов сервера или если вы имеете своё собственное решение для логирования.</td>
    </tr>
    <tr>
        <td>messageHoleLimit</td>
        <td>number</td>
        <td>3000</td>
        <td><a href="http://forum.sa-mp.com/showpost.php?p=2868955&postcount=14">Подробнее...</a></td>
    </tr>
    <tr>
        <td>messagesLimit</td>
        <td>number</td>
        <td>500</td>
        <td>Максимальное количество сообщений, которые пользователь может отправить за одну секунду.</td>
    </tr>
    <tr>
        <td>lagcompMode</td>
        <td>number</td>
        <td>1</td>
        <td>
            <ul>
                <li>0 - полностью отключает lagcomp.</li>
                <li>1 - включает lagcomp.</li>
                <li>2 - включает lagcomp только для позиции. Это означает, что для вращения игрока режим lagcomp работать не будет.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>acksLimit</td>
        <td>number</td>
        <td>3000</td>
        <td><a href="http://forum.sa-mp.com/showpost.php?p=2989045&postcount=1">Подробнее...</a></td>
    </tr>
    <tr>
        <td>playerTimeout</td>
        <td>number</td>
        <td>10000</td>
        <td>Время в миллисекундах, после которого игрок будет отключен от сервера с причиной "тайм-аут", если на протяжении этого времени не посылает никаких данных на сервер.</td>
    </tr>
    <tr>
        <td>minConnectionTime</td>
        <td>number</td>
        <td>0</td>
        <td>Время в миллисекундах, которое сервер будет ждать, прежде чем принять другое входящее соединение.</td>
    </tr>
    <tr>
        <td>connseedTime</td>
        <td>number</td>
        <td>300000</td>
        <td>Используйте, чтобы задать, как часто будет обновляться значение подключений cookie.</td>
    </tr>
    <tr>
        <td>sleep</td>
        <td>number</td>
        <td>5</td>
        <td>Время в миллисекундах, на протяжении которого основной sa-mp и raknet сетевой поток будет "спать" (ничего не делать во время каждого цикла синхронизации).</td>
    </tr>
    <tr>
        <td>connCookies</td>
        <td>boolean</td>
        <td>true</td>
        <td>Если задан false, это отключит систему подключений cookie, добавленную в 0.3.7.</td>
    </tr>
    <tr>
        <td>cookieLogging</td>
        <td>boolean</td>
        <td>true</td>
        <td>Если задан false, это отключит логирование cookies, запрошенных вновь подключившимися игроками.</td>
    </tr>
    <tr>
        <td>nodeOptions</td>
        <td>string</td>
        <td></td>
        <td>
            Node.js опции.<br />
            <a href="https://nodejs.org/api/cli.html">Подробнее...</a>
        </td>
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