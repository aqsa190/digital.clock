<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cyber Terminal</title>
<style>
    body {
        margin: 0;
        background: #0d1117;
        color: #00ff88;
        font-family: Consolas, monospace;
    }

    .container {
        display: flex;
        height: 100vh;
    }

    .sidebar {
        width: 220px;
        background: #161b22;
        padding: 20px;
        border-right: 1px solid #30363d;
    }

    .sidebar h2 {
        color: white;
    }

    .menu {
        margin-top: 20px;
    }

    .menu div {
        padding: 12px;
        margin: 8px 0;
        background: #21262d;
        border-radius: 6px;
        cursor: pointer;
    }

    .main {
        flex: 1;
        padding: 20px;
    }

    .terminal {
        background: black;
        height: 85%;
        padding: 20px;
        border-radius: 8px;
        overflow-y: auto;
        box-shadow: 0 0 20px rgba(0,255,136,0.2);
    }

    .status {
        display: flex;
        justify-content: space-between;
        margin-bottom: 15px;
        color: white;
    }

    .typing {
        white-space: pre-line;
    }
</style>
</head>
<body>

<div class="container">
    <div class="sidebar">
        <h2>CyberX</h2>
        <div class="menu">
            <div>Network Scan</div>
            <div>Data Logs</div>
            <div>System Access</div>
            <div>Security Check</div>
        </div>
    </div>

    <div class="main">
        <div class="status">
            <span>Status: Active</span>
            <span>Secure Connection</span>
        </div>

        <div class="terminal">
            <div id="output" class="typing"></div>
        </div>
    </div>
</div>

<script>
let lines = [
    "Initializing secure terminal...",
    "Scanning network...",
    "Checking firewall status...",
    "Encrypted connection established.",
    "Loading system modules...",
    "Access ready."
];

let output = document.getElementById("output");
let index = 0;

function typeLine() {
    if (index < lines.length) {
        output.innerHTML += lines[index] + "\\n";
        index++;
        setTimeout(typeLine, 1000);
    }
}

typeLine();
</script>

</body>
</html>
