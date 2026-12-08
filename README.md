
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I'm Sorry 🧸🌷</title>

<style>
* {
    box-sizing: border-box;
}

body {
    font-family: 'Comic Sans MS', cursive, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    background: linear-gradient(135deg, #DDEBCF, #A8C99A, #E7F0D9);
    overflow: hidden;
}

/* Main Card */
#content {
    background: #F2F7E9;
    border: 3px solid #91B681;
    border-radius: 25px;
    box-shadow: 0 10px 25px rgba(44, 83, 42, 0.2);
    padding: 30px 20px;
    text-align: center;
    width: 90%;
    max-width: 420px;
    z-index: 2;
}

/* Teddy Bear */
.bear {
    font-size: 85px;
    animation: bounce 2s infinite;
}

@keyframes bounce {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-12px);
    }
}

h1 {
    color: #527D46;
    font-size: 38px;
    margin: 10px;
}

p {
    color: #526B4A;
    line-height: 1.7;
    font-size: 16px;
}

/* Buttons */
button {
    font-family: inherit;
    font-size: 20px;
    border-radius: 15px;
    padding: 13px 25px;
    border: none;
    cursor: pointer;
    margin: 10px;
    transition: 0.3s;
    box-shadow: 0 5px 10px rgba(0,0,0,0.15);
}

#yesButton {
    background: #6FAF69;
    color: white;
}

#noButton {
    background: #D98282;
    color: white;
}

button:hover {
    transform: scale(1.08);
}

#message {
    display: none;
    color: #527D46;
    font-size: 16px;
    margin-top: 20px;
}

.small-text {
    font-size: 13px;
    color: #829B75;
}

/* Falling Tulips */
.tulip {
    position: fixed;
    top: -60px;
    font-size: 30px;
    animation: fall linear forwards;
    pointer-events: none;
    z-index: 1;
}

@keyframes fall {
    0% {
        transform: translateY(-10vh) rotate(0deg);
    }
    100% {
        transform: translateY(110vh) rotate(360deg);
    }
}

/* Decorative Flowers */
.decoration {
    position: fixed;
    font-size: 35px;
    opacity: 0.7;
    z-index: 0;
}
</style>
</head>

<body>

<!-- Background Decorations -->
<div class="decoration" style="top:5%; left:5%;">🌿</div>
<div class="decoration" style="top:15%; right:8%;">🌷</div>
<div class="decoration" style="bottom:8%; left:7%;">🍃</div>
<div class="decoration" style="bottom:10%; right:6%;">🌼</div>

<div id="content">

    <div class="bear">🧸🌷</div>

    <h1 id="question">I'm Sorry 🥺</h1>

    <p id="description">
        I know I made mistakes, and I'm truly sorry.
        I never intended to hurt you.
        I hope you know that I genuinely regret my actions.
    </p>

    <h3 style="color:#648B55;">
        Can you forgive me? 🥺
    </h3>

    <button id="yesButton">YES 🌷</button>
    <button id="noButton">NO 💔</button>

    <p id="message"></p>

    <p class="small-text">
        A little apology from someone who cares. 🤍
    </p>

</div>

<script>

let noClickCount = 0;

const yesButton = document.getElementById("yesButton");
const noButton = document.getElementById("noButton");
const message = document.getElementById("message");

// NO BUTTON
noButton.addEventListener("click", function() {

    noClickCount++;

    if (noClickCount == 1) {

        yesButton.style.fontSize = "30px";
        message.style.display = "block";
        message.innerText = "Please? I'm really sorry. 🥺";

    } else if (noClickCount == 2) {

        yesButton.style.fontSize = "40px";
        noButton.style.fontSize = "12px";

    } else if (noClickCount == 3) {

        yesButton.style.fontSize = "55px";
        noButton.style.fontSize = "8px";

    } else if (noClickCount >= 4 && noClickCount < 15) {

        noButton.style.position = "fixed";

        noButton.style.left =
        Math.random() * (window.innerWidth - noButton.offsetWidth) + "px";

        noButton.style.top =
        Math.random() * (window.innerHeight - noButton.offsetHeight) + "px";

        message.innerText = "I understand, but I'm still sorry. 🌷";

    } else {

        // BROKEN NO BUTTON
        noButton.innerText = "BROKEN 💔";
        noButton.disabled = true;

        noButton.style.position = "static";
        noButton.style.background = "#999999";
        noButton.style.color = "#eeeeee";
        noButton.style.fontSize = "16px";
        noButton.style.cursor = "not-allowed";
        noButton.style.opacity = "0.6";
        noButton.style.textDecoration = "line-through";
        noButton.style.transform = "rotate(-5deg)";

        message.style.display = "block";
        message.innerText =
        "Oh no! This button can't function anymore. 💔🥺";
    }
});

// YES BUTTON
yesButton.addEventListener("click", function() {

    document.getElementById("question").innerText =
    "Thank You! 🥺💚";

    document.getElementById("description").innerText =
    "I know that saying sorry won't change what happened. " +
    "I sincerely regret my actions. I promise to learn from my mistakes " +
    "and become a better person.";

    message.style.display = "block";

    message.innerHTML =
    "<strong>I hope we can be okay again. 🌷</strong><br><br>" +
    "Thank you for hearing me out. " +
    "Please take care always. 🧸💚";

    yesButton.style.display = "none";
    noButton.style.display = "none";

    // Falling Tulips
    for (let i = 0; i < 60; i++) {
        setTimeout(createTulip, i * 100);
    }

    // Continuous Tulip Animation
    setInterval(createTulip, 500);

});

// CREATE FALLING TULIPS
function createTulip() {

    const tulip = document.createElement("div");

    const flowers = ["🌷", "🌷", "🌷", "🌸"];

    tulip.className = "tulip";

    tulip.innerText =
    flowers[Math.floor(Math.random() * flowers.length)];

    tulip.style.left = Math.random() * 100 + "vw";

    tulip.style.animationDuration =
    (Math.random() * 3 + 3) + "s";

    tulip.style.fontSize =
    (Math.random() * 15 + 20) + "px";

    document.body.appendChild(tulip);

    setTimeout(() => {
        tulip.remove();
    }, 7000);
}

</script>

</body>
</html>
