/* =========================
   LOVE COUNTER
========================= */

const startDate = new Date("2026-01-21T00:00:00");

function updateCounter() {

    const now = new Date();

    let difference = now - startDate;

    const days = Math.floor(difference / (1000 * 60 * 60 * 24));

    difference %= (1000 * 60 * 60 * 24);

    const hours = Math.floor(difference / (1000 * 60 * 60));

    difference %= (1000 * 60 * 60);

    const minutes = Math.floor(difference / (1000 * 60));

    difference %= (1000 * 60);

    const seconds = Math.floor(difference / 1000);

    document.getElementById("days").textContent = days;

    document.getElementById("hours").textContent =
        String(hours).padStart(2, "0");

    document.getElementById("minutes").textContent =
        String(minutes).padStart(2, "0");

    document.getElementById("seconds").textContent =
        String(seconds).padStart(2, "0");
}

setInterval(updateCounter, 1000);

updateCounter();



/* =========================
   LOVE LETTER
========================= */

function openLetter() {

    const letter = document.getElementById("letter-content");

    letter.classList.toggle("show");

    createHearts(10);
}



/* =========================
   REASONS I LOVE YOU
========================= */

const reasons = [

    "Because your smile can make my whole day better. 💗",

    "Because talking to you never gets boring. 🌸",

    "Because you make ordinary moments feel special. 💕",

    "Because you are my favorite person. 🧸",

    "Because I love the way you make me feel. ❤️",

    "Because somehow you became such an important part of my life. 🌷",

    "Because every little memory with you matters to me. 💗",

    "Because you are my Mommy. 🥹❤️",

    "Because I simply love YOU. 💕"

];

function newReason() {

    const randomIndex =
        Math.floor(Math.random() * reasons.length);

    document.getElementById("reason").textContent =
        reasons[randomIndex];

    createHearts(8);
}



/* =========================
   SURPRISE
========================= */

function openSurprise() {

    const surprise =
        document.getElementById("surprise-message");

    surprise.classList.add("show");

    createHearts(40);

}



/* =========================
   MUSIC
========================= */

const music = document.getElementById("music");

function toggleMusic() {

    if (music.paused) {

        music.play();

    } else {

        music.pause();

    }

}



/* =========================
   I LOVE YOU BUTTON
========================= */

function showLove() {

    alert("I LOVE YOU SO MUCH, ACHRAF ❤️");

    createHearts(30);

}



/* =========================
   FLOATING HEARTS
========================= */

function createHeart() {

    const heart = document.createElement("div");

    heart.className = "heart";

    heart.textContent =
        Math.random() > 0.5 ? "💗" : "💕";

    heart.style.left =
        Math.random() * 100 + "vw";

    heart.style.fontSize =
        (15 + Math.random() * 25) + "px";

    heart.style.animationDuration =
        (4 + Math.random() * 5) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {

        heart.remove();

    }, 9000);

}


setInterval(createHeart, 900);



function createHearts(amount) {

    for (let i = 0; i < amount; i++) {

        setTimeout(createHeart, i * 80);

    }

}
