# red-alert-system
Red Aler - HTML prank website
<!DOCTYPE html><html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RED ALERT</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  min-height: 100vh;
  background: #a00000;
  color: white;
  font-family: Arial, sans-serif;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}
.box { padding: 25px; width: 100%; }
h1 { font-size: 36px; text-shadow: 0 0 15px red; }
input, button {
  padding: 14px;
  margin: 8px;
  border: none;
  border-radius: 8px;
  font-size: 18px;
}
button { background: white; color: darkred; }
#lock { display: none; }
#message { font-weight: bold; }
</style>
</head>
<body><div class="box">
  <div id="intro">
    <h1>ТЕБЯ ЗАМЕТИЛИ</h1>
    <h2>⚠ RED ALERT ⚠</h2>
    <p>Система обнаружила подозрительную активность...</p>
  </div>  <div id="lock">
    <h1>RED ALERT</h1>
    <h2>ВСЕ ТВОИ ДАННЫЕ ЗАШИФРОВАНЫ</h2>
    <p>Введите код разблокировки</p>
    <input id="pass" type="password" placeholder="Код">
    <br>
    <button onclick="check()">РАЗБЛОКИРОВАТЬ</button>
    <p id="message"></p>
  </div>
</div><script>
function playSound() {
  if (!("speechSynthesis" in window)) return;

  speechSynthesis.cancel();

  const speech = new SpeechSynthesisUtterance(
    "Внимание. Все твои данные зашифрованы."
  );

  speech.lang = "ru-RU";
  speech.rate = 0.85;
  speech.pitch = 0.65;
  speech.volume = 1;

  speechSynthesis.speak(speech);
}

window.addEventListener("load", () => {
  playSound();

  setTimeout(() => {
    document.getElementById("intro").style.display = "none";
    document.getElementById("lock").style.display = "block";
  }, 5000);
});

function check() {
  const password = document.getElementById("pass").value;

  if (password === "5466") {
    speechSynthesis.cancel();
    document.body.style.background = "green";

    document.querySelector(".box").innerHTML =
      "<h1>ДОСТУП ВОССТАНОВЛЕН</h1><p>Это была имитация предупреждения!</p>";
  } else {
    document.getElementById("message").textContent =
      "НЕВЕРНЫЙ КОД!";
  }
}
</script></body>
</html>
