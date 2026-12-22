# brain-challenge
A fun Game to Train Ur Brain .
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Brain Challenge</title>
<style>
body {
  margin: 0;
  padding: 20px;
  font-family: Arial, sans-serif;
  background: #17263c;
  color: white;
  text-align: center;
}
h1 { color: #a8c9ff; }
.game {
  background: white;
  color: #17263c;
  padding: 25px;
  border-radius: 20px;
  max-width: 450px;
  margin: 30px auto;
}
button {
  display: block;
  width: 100%;
  padding: 15px;
  margin: 10px 0;
  border: 0;
  border-radius: 12px;
  background: #477fc4;
  color: white;
  font-size: 17px;
  cursor: pointer;
}
button:disabled { opacity: .7; }
#result { font-weight: bold; }
</style>
</head>
<body>

<h1>🧠 Brain Challenge</h1>
<p>Trainiere dein Gehirn!</p>

<div class="game">
<h2 id="question"></h2>
<p id="puzzle"></p>
<div id="answers"></div>
<p id="result"></p>
<button id="next" hidden onclick="nextQuestion()">
Weiter
</button>
</div>

<script>
const questions = [
{
q:"Welche Zahl kommt als Nächstes?",
p:"2 · 4 · 8 · 16 · ?",
a:["20","24","32","36"],
c:2
},
{
q:"Was ist schwerer?",
p:"1 kg Federn oder 1 kg Eisen?",
a:["Federn","Eisen","Beides gleich schwer","Unklar"],
c:2
},
{
q:"Welche Zahl fehlt?",
p:"3 · 6 · 9 · ? · 15",
a:["10","11","12","13"],
c:2
},
{
q:"10 Schafe. Alle bis auf 3 laufen weg. Wie viele bleiben?",
p:"Denke genau nach!",
a:["3","7","10","0"],
c:0
},
{
q:"Welcher Buchstabe kommt als Nächstes?",
p:"A · C · E · G · ?",
a:["H","I","J","K"],
c:1
}
];

let current = 0;
let points = 0;
let finished = false;

function showQuestion() {
  let q = questions[current];
  document.getElementById("question").textContent = q.q;
  document.getElementById("puzzle").textContent = q.p;
  document.getElementById("result").textContent = "";
  document.getElementById("next").hidden = true;

  let area = document.getElementById("answers");
  area.innerHTML = "";

  q.a.forEach((answer, i) => {
    let button = document.createElement("button");
    button.textContent = answer;
    button.onclick = () => checkAnswer(i);
    area.appendChild(button);
  });
}

function checkAnswer(i) {
  let q = questions[current];
  let buttons = document.querySelectorAll("#answers button");

  buttons.forEach(b => b.disabled = true);

  if (i === q.c) {
    points += 10;
    document.getElementById("result").textContent =
      "🎉 Richtig! +10 Punkte";
  } else {
    document.getElementById("result").textContent =
      "Leider falsch! Versuche es weiter.";
  }

  document.getElementById("next").hidden = false;
}

function nextQuestion() {
  current++;

  if (current < questions.length) {
    showQuestion();
  } else {
    document.querySelector(".game").innerHTML =
      "<h2>🏆 Geschafft!</h2>" +
      "<h1>" + points + " / 50 Punkte</h1>" +
      "<button onclick='location.reload()'>Nochmal spielen</button>";
  }
}

showQuestion();
</script>

</body>
</html>
