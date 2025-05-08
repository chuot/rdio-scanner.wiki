<h1>🔁 Connecting Two Rdio-Scanner Instances</h1>
<p>If you're running two separate <strong>Rdio-Scanner</strong> instances and want one to send audio (upstream) to another (downstream), follow the steps below.</p>

<hr/>

<h2>✅ Step 1: Set Up the Receiving (Downstream) Instance</h2>
<ol>
  <li>Log in to the <strong>admin panel</strong> of the Rdio instance that will <em>receive</em> the audio.</li>
  <li>Go to the <strong>API Keys</strong> section and click <code>New API Key</code>.</li>
  <li>Copy the generated API key for later use.</li>
  <li>Under <strong>Ident</strong>, enter a name to help identify the sending server.</li>
  <li>Select the <strong>systems</strong> this key will have access to (default is all).</li>
  <li>Click <strong>Save</strong>.</li>
</ol>

<hr/>

<h2>🔁 Step 2: Set Up the Sending (Upstream) Instance</h2>
<ol>
  <li>Log in to the <strong>admin panel</strong> of the Rdio instance that will <em>send</em> the audio.</li>
  <li>Go to the <strong>Downstreams</strong> section and click <code>New Downstream</code>.</li>
  <li>Paste the API key copied from the receiving instance.</li>
  <li>For the <strong>URL</strong>, use one of the following:
    <ul>
      <li><code>http://127.0.0.1:3000</code> if on the same server</li>
      <li><code>http://192.168.1.20:3000</code> if on LAN</li>
      <li><code>https://rdio.domain.com</code> if hosted remotely with a domain</li>
    </ul>
  </li>
  <li>Select the same system(s) as before.</li>
  <li>Click <strong>Save</strong>.</li>
</ol>

<hr/>

<p>✅ Once configured, the upstream instance will forward audio to the downstream instance automatically. This is ideal for:</p>
<ul>
  <li>Relaying audio between departments</li>
  <li>Aggregating feeds</li>
  <li>Balancing server load</li>
</ul>
