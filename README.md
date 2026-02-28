<!DOCTYPE html>
<html>
<head>
  <title>Bluetooth Chat</title>
  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: #111;
      color: white;
    }
    input, button {
      padding: 10px;
      margin: 10px;
      border-radius: 8px;
      border: none;
    }
    button {
      background: blue;
      color: white;
      cursor: pointer;
    }
    #chatBox {
      display: none;
      margin-top: 20px;
    }
    #messages {
      height: 200px;
      overflow-y: auto;
      background: #222;
      padding: 10px;
      border-radius: 10px;
    }
  </style>
</head>
<body>

<h2>MASUKKAN KODE</h2>

<input type="text" id="codeInput" placeholder="Masukkan Kode">
<br>
<button onclick="generateCode()">BUAT KODE</button>
<button onclick="connectBluetooth()">MASUK</button>

<div id="chatBox">
  <h3>CHAT BLUETOOTH</h3>
  <div id="messages"></div>
  <input type="text" id="chatInput" placeholder="Ketik pesan...">
  <button onclick="sendMessage()">Kirim</button>
</div>

<script>
let myCode = "";

function generateCode() {
  myCode = Math.random().toString(36).substring(2,8).toUpperCase();
  document.getElementById("codeInput").value = myCode;
}

async function connectBluetooth() {
  const inputCode = document.getElementById("codeInput").value;

  if(inputCode.length < 4){
    alert("Kode tidak valid!");
    return;
  }

  try {
    const device = await navigator.bluetooth.requestDevice({
      acceptAllDevices: true
    });

    alert("Terhubung ke: " + device.name);
    document.getElementById("chatBox").style.display = "block";

  } catch(error) {
    alert("Bluetooth gagal: " + error);
  }
}

function sendMessage() {
  const input = document.getElementById("chatInput");
  const messages = document.getElementById("messages");

  const p = document.createElement("p");
  p.textContent = "Saya: " + input.value;
  messages.appendChild(p);

  input.value = "";
}
</script>

</body>
</html>
