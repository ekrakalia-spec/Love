<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Love ❤️</title>
<style>
body {
  margin:0;
  background:linear-gradient(135deg,#fff0f5,#ffd6e5);
  color:#9b4568;
  font-family:Georgia,serif;
  text-align:center;
}
header {padding:60px 20px 25px}
h1 {font-size:45px;font-weight:normal}
h2 {font-weight:normal}
.card {
  background:#ffffffdf;
  margin:18px;
  padding:25px;
  border-radius:25px;
  box-shadow:0 5px 20px #d88aa533;
}
button {
  background:#d86b96;
  color:white;
  border:0;
  padding:14px 22px;
  border-radius:30px;
  margin:7px;
  font-size:16px;
}
button:active {transform:scale(.96)}
.hidden {display:none}
.heart {font-size:45px;animation:pulse 1.2s infinite}
@keyframes pulse {
  50% {transform:scale(1.2)}
}
a {color:#b34d77}
</style>
</head>
<body>

<header>
<p>♡ A LITTLE WORLD MADE JUST FOR YOU ♡</p>
<h1>My Love 💗</h1>
<p>Every little piece of my heart belongs to you.</p>
<div class="heart">❤️</div>
<button onclick="show('quiz')">Open your surprise 💌</button>
</header>

<div class="card" id="quiz">
<h2>Do you love me? 🥺</h2>
<button onclick="answer(true)">YES ❤️</button>
<button onclick="answer(false)">NO 🙈</button>
<p id="answer"></p>
</div>

<div class="card">
<h2>Our little world 🌸</h2>
<p>Distance means so little when someone means so much.</p>
<p>You are my favourite person, my happiness and my home.</p>
</div>

<div class="card">
<h2>Open when... 💌</h2>
<button onclick="letter(0)">You miss me</button>
<button onclick="letter(1)">You feel sad</button>
<button onclick="letter(2)">You can't sleep</button>
<p id="letter"></p>
</div>

<div class="card">
<h2>A hug from me 🤗</h2>
<div class="heart">💗</div>
<button onclick="hug()">Send a hug</button>
<button onclick="kiss()">Send a kiss 😘</button>
<p id="hug"></p>
</div>

<div class="card">
<h2>One last thing, my love ❤️</h2>
<button onclick="show('final')">Open my letter 💌</button>
<p id="final" class="hidden">
My Love,<br><br>
Even though miles separate us, you are always in my heart.
I miss your smile, your voice and every little moment with you.
<br><br>
I would choose you in every lifetime.
Thank you for being my person.
<br><br>
Forever yours, your wife. ❤️
<br><br>
I LOVE YOU ENDLESSLY! 💗
</p>
</div>

<div class="card">
<h2>Our song 🎵</h2>
<p>Tap play for our special song.</p>
<input type="file" id="song" accept="audio/*">
<audio id="music" controls loop></audio>
</div>

<footer style="padding:30px">
Made with endless love, just for you. ♡
</footer>

<script>
function answer(yes) {
 document.getElementById("answer").innerText =
 yes ? "I LOVE YOU MORE! 😘❤️" :
 "EXCUSE ME HUSBAND! TRY AGAIN 😂💕";
}
function letter(n) {
 const messages = [
 "I wish I could be there to hold you. I miss you so much, my love. ❤️",
 "Remember, you are never alone. I'm always here for you. 💗",
 "Close your eyes and imagine my hug. Sweet dreams, my love. 🌙"
 ];
 document.getElementById("letter").innerText=messages[n];
}
function hug() {
 document.getElementById("hug").innerText="A BIG WARM HUG FROM YOUR WIFE! 🤗💗";
}
function kiss() {
 document.getElementById("hug").innerText="MWWWAAAAH! A MILLION KISSES! 😘💋";
}
function show(id) {
 document.getElementById(id).classList.remove("hidden");
 document.getElementById(id).scrollIntoView({behavior:"smooth"});
}
document.getElementById("song").onchange=function(){
 const music=document.getElementById("music");
 music.src=URL.createObjectURL(this.files[0]);
 music.play();
};
</script>
</body>
</html>
