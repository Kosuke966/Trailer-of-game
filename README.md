<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Blockworld — Cinematic Trailer</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html, body {
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: #000;
    font-family: Arial, Helvetica, sans-serif;
}

#trailer {
    position: relative;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: #07131c;
}

/* ---------------- SKY ---------------- */

.sky {
    position: absolute;
    inset: 0;
    background:
        linear-gradient(
            to bottom,
            #1976b9 0%,
            #56b9df 48%,
            #f7c96d 78%,
            #ef6b36 100%
        );
    transition: 5s;
}

.night .sky {
    background:
        linear-gradient(
            to bottom,
            #020617 0%,
            #071a3b 45%,
            #182b52 75%,
            #4c3154 100%
        );
}

/* ---------------- SUN ---------------- */

.sun {
    position: absolute;
    width: 130px;
    height: 130px;
    right: 15%;
    top: 15%;
    background: #fff3a3;
    box-shadow:
        0 0 30px #fff3a3,
        0 0 80px #ffb347;
    image-rendering: pixelated;
    transition: 5s;
}

.night .sun {
    opacity: 0;
    transform: translateY(200px);
}

/* ---------------- MOON ---------------- */

.moon {
    position: absolute;
    width: 90px;
    height: 90px;
    right: 16%;
    top: 13%;
    background: #eee;
    opacity: 0;
    box-shadow: 0 0 35px #fff;
    transition: 5s;
}

.night .moon {
    opacity: 1;
}

/* ---------------- STARS ---------------- */

.stars {
    position: absolute;
    inset: 0;
    opacity: 0;
    transition: 5s;
}

.night .stars {
    opacity: 1;
}

.star {
    position: absolute;
    width: 3px;
    height: 3px;
    background: white;
    box-shadow: 0 0 8px white;
}

/* ---------------- CLOUDS ---------------- */

.cloud {
    position: absolute;
    width: 180px;
    height: 35px;
    background: rgba(255,255,255,.7);
    box-shadow:
        50px -20px rgba(255,255,255,.7),
        100px 0 rgba(255,255,255,.7);
    opacity: .65;
    animation: cloudMove 30s linear infinite;
}

.cloud.one {
    top: 18%;
    left: -250px;
}

.cloud.two {
    top: 30%;
    left: -500px;
    transform: scale(.7);
    animation-duration: 42s;
}

@keyframes cloudMove {
    to { left: 120%; }
}

/* ---------------- MOUNTAINS ---------------- */

.mountains {
    position: absolute;
    bottom: 28%;
    left: 0;
    width: 100%;
    height: 35%;
}

.mountain {
    position: absolute;
    bottom: 0;
    width: 0;
    height: 0;
    border-left: 180px solid transparent;
    border-right: 180px solid transparent;
    border-bottom: 300px solid #31505b;
}

.mountain:nth-child(1) {
    left: -100px;
}

.mountain:nth-child(2) {
    left: 18%;
    border-bottom-color: #263f4b;
    transform: scale(1.3);
}

.mountain:nth-child(3) {
    left: 52%;
    border-bottom-color: #355966;
    transform: scale(.9);
}

.mountain:nth-child(4) {
    left: 75%;
    border-bottom-color: #263f4b;
    transform: scale(1.4);
}

/* ---------------- GROUND ---------------- */

.ground {
    position: absolute;
    left: 0;
    bottom: 0;
    width: 100%;
    height: 32%;
    background:
        linear-gradient(
            #55a83d 0 13%,
            #79502d 13% 100%
        );
}

.grass {
    position: absolute;
    bottom: 29%;
    left: 0;
    width: 100%;
    height: 35px;
    background: #55a83d;
}

/* block pattern */
.ground::after {
    content: "";
    position: absolute;
    inset: 40px 0 0;
    background-image:
        linear-gradient(90deg, rgba(0,0,0,.12) 2px, transparent 2px),
        linear-gradient(rgba(0,0,0,.12) 2px, transparent 2px);
    background-size: 50px 50px;
}

/* ---------------- TREES ---------------- */

.tree {
    position: absolute;
    bottom: 29%;
    width: 35px;
    height: 130px;
    background: #70452b;
    z-index: 4;
}

.tree::before {
    content: "";
    position: absolute;
    width: 120px;
    height: 100px;
    left: -42px;
    top: -70px;
    background: #23752f;
    box-shadow:
        30px -30px #2e8735,
        60px 0 #2b8031,
        20px 30px #1e6828;
}

.tree.a { left: 9%; transform: scale(.8); }
.tree.b { left: 28%; transform: scale(1.15); }
.tree.c { right: 13%; transform: scale(.9); }

/* ---------------- PLAYER ---------------- */

.player {
    position: absolute;
    bottom: 29%;
    left: 47%;
    width: 70px;
    height: 150px;
    z-index: 10;
    transform-origin: bottom;
    transition: 1s;
}

.head {
    position: absolute;
    width: 62px;
    height: 62px;
    left: 4px;
    top: 0;
    background: #9a623d;
    border: 4px solid #4c2f1e;
}

.hair {
    position: absolute;
    width: 62px;
    height: 18px;
    left: 4px;
    top: 0;
    background: #3a2418;
}

.eye {
    position: absolute;
    width: 8px;
    height: 8px;
    background: #111;
    top: 31px;
}

.eye.left { left: 18px; }
.eye.right { right: 18px; }

.body {
    position: absolute;
    width: 66px;
    height: 70px;
    left: 2px;
    top: 62px;
    background: #2475bd;
    border: 4px solid #16466e;
}

.arm {
    position: absolute;
    width: 20px;
    height: 70px;
    top: 63px;
    background: #9a623d;
}

.arm.left { left: -18px; }
.arm.right { right: -18px; }

.leg {
    position: absolute;
    width: 28px;
    height: 65px;
    top: 130px;
    background: #292e78;
}

.leg.left { left: 5px; }
.leg.right { right: 5px; }

/* ---------------- SWORD ---------------- */

.sword {
    position: absolute;
    right: -80px;
    top: 80px;
    width: 90px;
    height: 15px;
    background: #d7e8ef;
    transform: rotate(-45deg);
    box-shadow: 0 0 10px white;
}

.sword::before {
    content: "";
    position: absolute;
    width: 12px;
    height: 45px;
    left: 0;
    top: -15px;
    background: #8b5a2b;
}

/* ---------------- CREEPER ---------------- */

.creeper {
    position: absolute;
    bottom: 29%;
    right: -180px;
    width: 65px;
    height: 150px;
    z-index: 9;
    transition: right 3s ease;
}

.creeper .c-head {
    width: 65px;
    height: 65px;
    background: #42a83e;
    border: 5px solid #267228;
    position: absolute;
    top: 0;
}

.creeper .c-body {
    position: absolute;
    top: 60px;
    left: 12px;
    width: 41px;
    height: 75px;
    background: #3c9d39;
}

.c-eye {
    position: absolute;
    width: 15px;
    height: 15px;
    background: #111;
    top: 18px;
}

.c-eye.one { left: 12px; }
.c-eye.two { right: 12px; }

.c-mouth {
    position: absolute;
    width: 35px;
    height: 28px;
    left: 10px;
    bottom: 7px;
    background: #111;
}

.c-leg {
    position: absolute;
    width: 18px;
    height: 45px;
    background: #328b31;
    top: 125px;
}

.c-leg.one { left: 2px; }
.c-leg.two { left: 27px; }

/* ---------------- PARTICLES ---------------- */

.particle {
    position: absolute;
    width: 6px;
    height: 6px;
    background: #fff;
    pointer-events: none;
    animation: particle 1s ease-out forwards;
}

@keyframes particle {
    from {
        transform: translate(0,0) scale(1);
        opacity: 1;
    }
    to {
        transform: translate(
            var(--x),
            var(--y)
        ) rotate(720deg) scale(0);
        opacity: 0;
    }
}

/* ---------------- CINEMATIC LETTERBOX ---------------- */

.bar {
    position: absolute;
    left: 0;
    width: 100%;
    height: 11vh;
    background: black;
    z-index: 50;
}

.bar.top { top: 0; }
.bar.bottom { bottom: 0; }

/* ---------------- TEXT ---------------- */

.title {
    position: absolute;
    z-index: 60;
    width: 100%;
    text-align: center;
    top: 40%;
    color: white;
    opacity: 0;
    transform: scale(1.5);
    text-shadow:
        5px 5px 0 #111,
        0 0 30px rgba(255,255,255,.8);
    transition: 1.5s;
}

.title.show {
    opacity: 1;
    transform: scale(1);
}

.title h1 {
    font-size: clamp(55px, 10vw, 150px);
    letter-spacing: 8px;
    font-weight: 900;
}

.title p {
    margin-top: 15px;
    font-size: clamp(12px, 2vw, 25px);
    letter-spacing: 10px;
}

/* ---------------- SUBTITLE ---------------- */

.subtitle {
    position: absolute;
    z-index: 60;
    width: 100%;
    top: 72%;
    text-align: center;
    color: white;
    font-size: clamp(18px, 3vw, 40px);
    letter-spacing: 5px;
    opacity: 0;
    transition: 1s;
    text-shadow: 3px 3px 0 #000;
}

/* ---------------- FLASH ---------------- */

.flash {
    position: absolute;
    inset: 0;
    background: white;
    opacity: 0;
    z-index: 100;
    pointer-events: none;
}

.flash.active {
    animation: flash .35s ease-out;
}

@keyframes flash {
    0% { opacity: .95; }
    100% { opacity: 0; }
}

/* ---------------- VIGNETTE ---------------- */

.vignette {
    position: absolute;
    inset: 0;
    z-index: 45;
    pointer-events: none;
    background:
        radial-gradient(
            circle,
            transparent 35%,
            rgba(0,0,0,.75) 100%
        );
}

/* ---------------- START SCREEN ---------------- */

.start {
    position: absolute;
    inset: 0;
    z-index: 200;
    background: rgba(0,0,0,.88);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    color: white;
}

.start h2 {
    font-size: clamp(35px, 6vw, 80px);
    letter-spacing: 8px;
    text-shadow: 5px 5px #111;
}

.start p {
    margin: 15px 0 35px;
    color: #bbb;
    letter-spacing: 3px;
}

.start button {
    padding: 18px 55px;
    font-size: 20px;
    font-weight: bold;
    color: white;
    background: #3c9b38;
    border: 4px solid #1e5c22;
    cursor: pointer;
    box-shadow: 0 8px 0 #183f1b;
    transition: .15s;
}

.start button:hover {
    transform: translateY(3px);
    box-shadow: 0 5px 0 #183f1b;
}

.start.hide {
    animation: startOut 1s forwards;
}

@keyframes startOut {
    to {
        opacity: 0;
        pointer-events: none;
    }
}

/* ---------------- SHAKE ---------------- */

.shake {
    animation: shake .5s;
}

@keyframes shake {
    0%,100% { transform: translate(0); }
    20% { transform: translate(-12px, 7px); }
    40% { transform: translate(10px, -5px); }
    60% { transform: translate(-7px, -8px); }
    80% { transform: translate(8px, 5px); }
}

/* ---------------- FINAL ---------------- */

.final {
    position: absolute;
    inset: 0;
    z-index: 150;
    background: #000;
    color: white;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    opacity: 0;
    pointer-events: none;
    transition: 2s;
}

.final.show {
    opacity: 1;
}

.final h1 {
    font-size: clamp(50px, 10vw, 140px);
    letter-spacing: 10px;
    text-shadow:
        6px 6px #333,
        0 0 35px #7cff68;
}

.final p {
    margin-top: 25px;
    color: #aaa;
    letter-spacing: 7px;
}

/* ---------------- MOBILE ---------------- */

@media(max-width:700px) {
    .player {
        left: 42%;
        transform: scale(.75);
    }

    .creeper {
        transform: scale(.75);
    }

    .tree {
        transform: scale(.6) !important;
    }
}
</style>
</head>

<body>

<div id="trailer">

    <div class="sky"></div>
    <div class="sun"></div>
    <div class="moon"></div>

    <div class="stars">
        <div class="star" style="left:8%;top:15%"></div>
        <div class="star" style="left:18%;top:25%"></div>
        <div class="star" style="left:28%;top:12%"></div>
        <div class="star" style="left:38%;top:20%"></div>
        <div class="star" style="left:48%;top:9%"></div>
        <div class="star" style="left:58%;top:25%"></div>
        <div class="star" style="left:68%;top:14%"></div>
        <div class="star" style="left:78%;top:28%"></div>
        <div class="star" style="left:88%;top:11%"></div>
    </div>

    <div class="cloud one"></div>
    <div class="cloud two"></div>

    <div class="mountains">
        <div class="mountain"></div>
        <div class="mountain"></div>
        <div class="mountain"></div>
        <div class="mountain"></div>
    </div>

    <div class="ground"></div>
    <div class="grass"></div>

    <div class="tree a"></div>
    <div class="tree b"></div>
    <div class="tree c"></div>

    <!-- PLAYER -->
    <div class="player" id="player">
        <div class="head">
            <div class="hair"></div>
            <div class="eye left"></div>
            <div class="eye right"></div>
        </div>

        <div class="body"></div>

        <div class="arm left"></div>
        <div class="arm right"></div>

        <div class="leg left"></div>
        <div class="leg right"></div>

        <div class="sword"></div>
    </div>

    <!-- CREEPER -->
    <div class="creeper" id="creeper">
        <div class="c-head">
            <div class="c-eye one"></div>
            <div class="c-eye two"></div>
            <div class="c-mouth"></div>
        </div>

        <div class="c-body"></div>
        <div class="c-leg one"></div>
        <div class="c-leg two"></div>
    </div>

    <div class="subtitle" id="subtitle"></div>

    <div class="title" id="title">
        <h1>BLOCKWORLD</h1>
        <p>THE ADVENTURE BEGINS</p>
    </div>

    <div class="flash" id="flash"></div>
    <div class="vignette"></div>

    <div class="bar top"></div>
    <div class="bar bottom"></div>

    <!-- START -->
    <div class="start" id="start">
        <h2>BLOCKWORLD</h2>
        <p>A CINEMATIC FAN TRAILER</p>
        <button onclick="startTrailer()">▶ WATCH TRAILER</button>
    </div>

    <!-- FINAL -->
    <div class="final" id="final">
        <h1>BLOCKWORLD</h1>
        <p>COMING SOON</p>
    </div>

</div>

<script>

const trailer = document.getElementById("trailer");
const start = document.getElementById("start");
const title = document.getElementById("title");
const subtitle = document.getElementById("subtitle");
const player = document.getElementById("player");
const creeper = document.getElementById("creeper");
const flash = document.getElementById("flash");
const finalScreen = document.getElementById("final");

let audioCtx;

function sound(type) {

    if (!audioCtx) return;

    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();

    osc.connect(gain);
    gain.connect(audioCtx.destination);

    const now = audioCtx.currentTime;

    if (type === "boom") {

        osc.type = "sawtooth";
        osc.frequency.setValueAtTime(100, now);
        osc.frequency.exponentialRampToValueAtTime(30, now + .6);

        gain.gain.setValueAtTime(.35, now);
        gain.gain.exponentialRampToValueAtTime(.001, now + .7);

        osc.start(now);
        osc.stop(now + .7);

    } else if (type === "hit") {

        osc.type = "square";
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.exponentialRampToValueAtTime(60, now + .15);

        gain.gain.setValueAtTime(.2, now);
        gain.gain.exponentialRampToValueAtTime(.001, now + .2);

        osc.start(now);
        osc.stop(now + .2);

    } else if (type === "rise") {

        osc.type = "sine";
        osc.frequency.setValueAtTime(100, now);
        osc.frequency.exponentialRampToValueAtTime(700, now + 2);

        gain.gain.setValueAtTime(.001, now);
        gain.gain.exponentialRampToValueAtTime(.15, now + 1);
        gain.gain.exponentialRampToValueAtTime(.001, now + 2);

        osc.start(now);
        osc.stop(now + 2);
    }
}

function particleBurst(amount = 30) {

    for(let i = 0; i < amount; i++) {

        const p = document.createElement("div");

        p.className = "particle";

        p.style.left = "50%";
        p.style.top = "55%";

        p.style.setProperty(
            "--x",
            `${(Math.random() - .5) * 700}px`
        );

        p.style.setProperty(
            "--y",
            `${(Math.random() - .5) * 500}px`
        );

        p.style.background =
            Math.random() > .5 ? "#8cff63" : "#eee";

        trailer.appendChild(p);

        setTimeout(() => p.remove(), 1000);
    }
}

function screenFlash() {

    flash.classList.remove("active");

    void flash.offsetWidth;

    flash.classList.add("active");
}

function text(message, time = 2500) {

    subtitle.textContent = message;
    subtitle.style.opacity = "1";

    setTimeout(() => {
        subtitle.style.opacity = "0";
    }, time);
}

function wait(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function startTrailer() {

    audioCtx = new (
        window.AudioContext ||
        window.webkitAudioContext
    )();

    start.classList.add("hide");

    await wait(1000);

    /* SCENE 1 */

    sound("rise");

    text("IN A WORLD MADE OF BLOCKS...", 2800);

    await wait(3000);

    /* SCENE 2 */

    document.body.classList.add("shake");

    player.style.transform = "scale(1.15)";

    text("ONE PLAYER MUST SURVIVE.", 2500);

    await wait(2800);

    /* SUNSET */

    document.querySelector(".sky").style.filter =
        "brightness(.7) saturate(1.4)";

    await wait(1200);

    /* NIGHT */

    trailer.classList.add("night");

    text("BUT NIGHT CHANGES EVERYTHING.", 2800);

    await wait(3000);

    /* CREEPER */

    creeper.style.right = "25%";

    sound("rise");

    text("YOU ARE NOT ALONE.", 2200);

    await wait(2400);

    /* PLAYER ATTACK */

    player.style.transform =
        "rotate(-8deg) scale(1.2)";

    sound("hit");

    await wait(500);

    player.style.transform =
        "rotate(8deg) scale(1.2)";

    sound("hit");

    await wait(700);

    /* CREEPER EXPLOSION */

    screenFlash();
    sound("boom");

    creeper.style.transform =
        "scale(2) rotate(30deg)";

    creeper.style.opacity = "0";

    trailer.classList.remove("shake");
    void trailer.offsetWidth;
    trailer.classList.add("shake");

    particleBurst(70);

    text("RUN.", 1000);

    await wait(1300);

    /* TITLE */

    title.classList.add("show");

    sound("boom");

    await wait(4000);

    title.classList.remove("show");

    await wait(1200);

    /* FINAL */

    finalScreen.classList.add("show");

    sound("rise");
}

/* keyboard shortcut */

document.addEventListener("keydown", e => {

    if(e.code === "Space" &&
       !start.classList.contains("hide")) {

        startTrailer();

    }

});

</script>

</body>
</html>
