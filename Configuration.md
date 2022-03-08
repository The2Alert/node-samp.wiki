[Home](Home) **▸ Configuration**

The server configuration can be defined:
<ul>
    <li>By default: via the <code>samp-conf.[json|json5|yml|yaml]</code> file in the package root.</li>
    <li>Explicitly using the <code>-c</code> flag in <code>nodesamp</code>.</li>
</ul>
<p>The configuration file supports three formats: JSON, JSON5 и YAML.</p>
<p>Parameters:</p>
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Default value</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>lanMode</td>
        <td>boolean</td>
        <td>false</td>
        <td>Local network connection.</td>
    </tr>
    <tr>
        <td>maxPlayers</td>
        <td>number</td>
        <td>50</td>
        <td>The maximum number of players on the server.</td>
    </tr>
    <tr>
        <td>announce</td>
        <td>boolean</td>
        <td>false</td>
        <td>Allows servers to be displayed in the SA-MP master list (the "Internet" tab).</td>
    </tr>
    <tr>
        <td>query</td>
        <td>boolean</td>
        <td>true</td>
        <td>Allows you to send requests to the server. If this is disabled, the server information will not be displayed in the server browser.</td>
    </tr>
    <tr>
        <td>port</td>
        <td>number</td>
        <td>7777</td>
        <td>The port that the server will use for communication can be changed here.</td>
    </tr>
    <tr>
        <td>hostName</td>
        <td>string</td>
        <td>SA-MP 0.3 Server</td>
        <td>This is the name that will be displayed in the server browser for other users to view.</td>
    </tr>
    <tr>
        <td>webUrl</td>
        <td>string</td>
        <td>www.sa-mp.com</td>
        <td>This is a website that people can visit to get more information about the server.</td>
    </tr>
    <tr>
        <td>rconPassword</td>
        <td>string</td>
        <td></td>
        <td>This is the password used to administer the server and use rcon.</td>
    </tr>
    <tr>
        <td>plugins</td>
        <td>({platform: string, path: string} | string)[]</td>
        <td>[]</td>
        <td>List of plugins used.</td>
    </tr>
    <tr>
        <td>pluginsPath</td>
        <td>string</td>
        <td>./plugins</td>
        <td>The path to the plugins folder.</td>
    </tr>
    <tr>
        <td>password</td>
        <td>string</td>
        <td></td>
        <td>Locking the server with a password is another option that is available to the rcon server administrator. You can use this feature to prevent unwanted visitors from entering the server.</td>
    </tr>
    <tr>
        <td>mapName</td>
        <td>string</td>
        <td>San Andreas</td>
        <td>The name of the map that will be displayed in the server browser.</td>
    </tr>
    <tr>
        <td>language</td>
        <td>string</td>
        <td>English</td>
        <td>Defines the language used on the server. This way players can filter servers by language in the server browser.</td>
    </tr>
    <tr>
        <td>bind</td>
        <td>string</td>
        <td></td>
        <td>Forces the server to start only from a specific IP. This IP must match the IP assigned by the server's network card. This is useful for running multiple servers on the same port on the same computer.</td>
    </tr>
    <tr>
        <td>rcon</td>
        <td>boolean</td>
        <td>true</td>
        <td>If set to false, the remote control function via the console will be disabled.</td>
    </tr>
    <tr>
        <td>maxNpc</td>
        <td>number</td>
        <td>0</td>
        <td>The maximum number of NPCs (bots) that can join your server.</td>
    </tr>
    <tr>
        <td>onfootRate</td>
        <td>number</td>
        <td>40</td>
        <td>The minimum time in milliseconds after which the client will update the server with new data while running/walking.</td>
    </tr>
    <tr>
        <td>incarRate</td>
        <td>number</td>
        <td>40</td>
        <td>The minimum time in milliseconds after which the client will update the server with new data while in transport.</td>
    </tr>
    <tr>
        <td>weaponRate</td>
        <td>number</td>
        <td>40</td>
        <td>The minimum time in milliseconds after which the client will update the server with new data during the firing of weapons.</td>
    </tr>
    <tr>
        <td>streamDistance</td>
        <td>number</td>
        <td>300</td>
        <td>The distance along the X, Y axes of the planes on which server objects will be displayed for connected players.</td>
    </tr>
    <tr>
        <td>streamRate</td>
        <td>number</td>
        <td>1000</td>
        <td>The number of milliseconds that must elapse before the server updates the streaming data for each player again.</td>
    </tr>
    <tr>
        <td>timeStamp</td>
        <td>boolean</td>
        <td>true</td>
        <td>Enabling/Disabling time marking.</td>
    </tr>
    <tr>
        <td>logQueries</td>
        <td>boolean</td>
        <td>false</td>
        <td>This logs all requests sent by players to the server, which is significantly useful during DDoS attacks.</td>
    </tr>
    <tr>
        <td>logTimeFormat</td>
        <td>string</td>
        <td>[%H:%M:%S]</td>
        <td>Allows you to configure the timestamp format.</td>
    </tr>
    <tr>
        <td>output</td>
        <td>boolean</td>
        <td>false</td>
        <td>Enabling/Disabling duplication of log messages (for example, printed with print/printf from game modes or logprintf from plugins) in the server console.</td>
    </tr>
    <tr>
        <td>gameModeText</td>
        <td>string</td>
        <td>Unknown</td>
        <td>Set the text of the game mode.</td>
    </tr>
    <tr>
        <td>chatLogging</td>
        <td>boolean</td>
        <td>true</td>
        <td>Enabling/disabling game chat logging. It is useful to disable it to prevent an increase in the size of server logs or if you have your own logging solution.</td>
    </tr>
    <tr>
        <td>messageHoleLimit</td>
        <td>number</td>
        <td>3000</td>
        <td><a href="http://forum.sa-mp.com/showpost.php?p=2868955&postcount=14">More detailed...</a></td>
    </tr>
    <tr>
        <td>messagesLimit</td>
        <td>number</td>
        <td>500</td>
        <td>The maximum number of messages a user can send in one second.</td>
    </tr>
    <tr>
        <td>lagcompMode</td>
        <td>number</td>
        <td>1</td>
        <td>
            <ul>
                <li>0 - completely disables lagcomp.</li>
                <li>1 - enables lagcomp.</li>
                <li>2 - enables lagcomp for position only. This means that lagcomp mode will not work for player rotation.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>acksLimit</td>
        <td>number</td>
        <td>3000</td>
        <td><a href="http://forum.sa-mp.com/showpost.php?p=2989045&postcount=1">More detailed...</a></td>
    </tr>
    <tr>
        <td>playerTimeout</td>
        <td>number</td>
        <td>10000</td>
        <td>The time in milliseconds after which the player will be disconnected from the server with the reason "timeout", if during this time he does not send any data to the server.</td>
    </tr>
    <tr>
        <td>minConnectionTime</td>
        <td>number</td>
        <td>0</td>
        <td>The time in milliseconds that the server will wait before accepting another incoming connection.</td>
    </tr>
    <tr>
        <td>connseedTime</td>
        <td>number</td>
        <td>300000</td>
        <td>Use to set how often the cookie connection value will be updated.</td>
    </tr>
    <tr>
        <td>sleep</td>
        <td>number</td>
        <td>5</td>
        <td>The time in milliseconds during which the main sa-mp and raknet network stream will "sleep" (do nothing during each synchronization cycle).</td>
    </tr>
    <tr>
        <td>connCookies</td>
        <td>boolean</td>
        <td>true</td>
        <td>If set to false, this will disable the cookie connection system added in 0.3.7.</td>
    </tr>
    <tr>
        <td>cookieLogging</td>
        <td>boolean</td>
        <td>true</td>
        <td>If set to false, this will disable the logging of cookies requested by newly connected players.</td>
    </tr>
    <tr>
        <td>nodeOptions</td>
        <td>string</td>
        <td></td>
        <td>
            Node.js options.<br />
            <a href="https://nodejs.org/api/cli.html">More detailed...</a>
        </td>
    </tr>
</table>
<p>Example:</p>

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