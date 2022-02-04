[Home](Home) **▸ AMX API**

<h2>Definition</h2>
<p><b>AMX</b> - Pawn Abstract Machine (for the Pawn language).</p>
<h2>Functions</h2>
<ol>
    <li>
        <code>amx.callNative(name: string, paramTypes: string, ...params: (number | string | number[])[]): {retval: number} & Array&lt;number | string | number[]&gt;</code><br />
        <p>Call native function.</p>
        <b>Arguments:</b>
        <ul>
            <li><code>name</code> - function name.</li>
            <li>
                <code>paramTypes</code> - types of function parameters.<br />
                Types of parameters:
                <ul>
                    <li><code>i</code> - integer.</li>
                    <li><code>f</code> - float.</li>
                    <li><code>s</code> - string.</li>
                    <li><code>a</code> - array of integers.</li>
                    <li><code>v</code> - array of floats.</li>
                    <li><code>I</code> - reference to integer.</li>
                    <li><code>F</code> - reference to float.</li>
                    <li><code>S</code> - reference to string.</li>
                    <li><code>A</code> - reference to array of integers.</li>
                    <li><code>V</code> - reference to array of floats.</li>
                </ul>
            </li>
            <li><code>...params</code> - values of function parameters.</li>
        </ul>
        <p>
            <b>Return value:</b>
            <br />
            Returned <code>retval</code> and reference values.
        </p>
        <br />
    </li>
    <li>
        <code>amx.callNativeInFloat(name: string, paramTypes: string, ...params: (number | string | number[])[]): {retval: number} & Array&lt;number | string | number[]&gt;</code><br />
        <p>Similar to the <code>callNative</code> function, except that a floating-point number is returned.</p>
        <br />
    </li>
    <li>
        <code>amx.onPublicCall(eventName: string, paramTypes: string, callback: (...params: (number | string | number[])[]) => number | void): {paramTypes: string, callback: Function}</code><br />
        <p>Register public function listener.</p>
        <b>Arguments:</b>
        <ul>
            <li><code>eventName</code> - function name.</li>
            <li>
                <code>paramTypes</code> - types of function parameters.<br />
                Types of parameters:
                <ul>
                    <li><code>i</code> - integer.</li>
                    <li><code>f</code> - float.</li>
                    <li><code>s</code> - string.</li>
                    <li><code>a</code> - array of integers.</li>
                    <li><code>v</code> - array of floats.</li>
                </ul>
            </li>
            <li><code>callback</code> - function that is called when a public function is called.</li>
        </ul>
        <p>
            <b>Return value:</b>
            <br />
            Return listener.
        </p>
        <br />
    </li>
    <li>
        <code>amx.removePublic(eventName: string): boolean</code><br />
        <p>Removes listeners of public functions.</p>
        <b>Arguments:</b>
        <ul>
            <li><code>eventName</code> - function name.</li>
        </ul>
        <p>
            <b>Return value:</b>
            <br />
            Returns <code>true</code> if listeners have been deleted, otherwise <code>false</code>.
        </p>
        <br />
    </li>
</ol>
<h2>Examples</h2>
<p>Calling native function:</p>

```typescript
import * as amx from "@sa-mp/amx";

amx.callNative("SendRconCommand", "s", "cmdlist");
```

<p>Creating public function listener:</p>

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