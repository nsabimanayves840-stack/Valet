# Valet
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Holly ❤️</title>
<style>
body {
    margin: 0;
    padding: 0;
    overflow-x: hidden;
    min-height: 100vh;
    font-family: Arial, sans-serif;
    color: white;

    /* Background image */
    background-image: url("Screenshot\ 2026-02-14\ 083939.png"); /* Make sure bg.png is in same folder */
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}

/* Dark overlay */
body::before {
    content: "";
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    z-index: -1;
}

/* Main title */
h1 {
    text-align: center;
    margin-top: 50px;
    font-size: 50px;
}

p {
    text-align: center;
    font-size: 20px;
}

/* Sections */
.section {
    max-width: 700px;
    margin: 30px auto;
    padding: 20px;
    background: rgba(230, 36, 36, 0.6);
    border-radius: 15px;
    box-shadow: 0 0 20px rgba(255, 182, 193, 0.3);
}

.section h2 {
    text-align: center;
}

.section p {
    line-height: 1.8;
    font-size: 18px;
}

/* Button */
button {
    display: block;
    margin: 30px auto;
    padding: 10px 20px;
    border: none;
    border-radius: 20px;
    background-color: #ff4b7d;
    color: white;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background-color: #ff1e5a;
}

/* Hidden Message */
#hiddenMessage {
    display: none;
    margin-top: 20px;
    font-size: 20px;
    color: #ffb6c1;
    text-align: center;
}

/* Footer */
.footer {
    text-align: center;
    margin-top: 60px;
    margin-bottom: 30px;
    font-size: 16px;
    opacity: 0.8;
}

/* Floating heart */
.heart {
    position: fixed;
    bottom: -10px;
    animation: floatUp linear forwards;
    pointer-events: none;
    z-index: 9999;
}

/* Animation */
@keyframes floatUp {
    0% {
        transform: translateY(0) scale(1);
        opacity: 1;
    }
    100% {
        transform: translateY(-100vh) scale(1.5);
        opacity: 0;
    }
}
</style>
</head>
<body>

<h1>To My Love, BBY MM ❤️</h1>
<p>Celebrating 3 Beautiful Years Together</p>

<div class="section">
    <h2>My Heart</h2>
    <p>
        Holly, these Three years have not just been time — they have been growth, lessons, memories, and love.
        You have seen me at my best and at my lowest, and you still stayed.
        That alone means more than anything I could ever buy.
    </p>
</div>

<div class="section">
    <h2>Why I Choose You</h2>
    <p>
        I choose you because you understand me.  
        I choose you because you push me to become better.  
        I choose you because your presence brings peace to my chaos.  
        I choose you because you are not just my girlfriend — you are my partner.
    </p>
</div>

<div class="section">
    <h2>Our Journey</h2>
    <p>
        Three years is not a joke.  
        We have grown from who we were into who we are becoming.
        And I am proud of us.
        Proud of our strength.
        Proud of our patience.
        Proud of our love.
    </p>
</div>

<div class="section">
    <h2>My Promise</h2>
    <p>
        I may not have everything right now, but I am building myself.
        Building my future for us.
        I want you beside me.
        Not just for Valentine's.
        Not just for now.
        But for life.
    </p>
</div>

<button onclick="showMessage()">Click Me ❤️</button>

<p id="hiddenMessage" style="display:none; margin-top:20px; font-size:20px; color:#ffb6c1;">
    No matter where life takes us, you will always have a special place in my heart. ❤️
</p>

<div class="footer">
    Made with love by Mr.smoove
</div>

<script>
function showMessage() {
    document.getElementById("hiddenMessage").style.display = "block";
}
// Floating hearts animation
function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "💖";

    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (Math.random() * 25 + 15) + "px";
    heart.style.animationDuration = (Math.random() * 4 + 4) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 8000);
}

setInterval(createHeart, 300);
</script>
</body>
</html>
