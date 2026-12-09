<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Shelby's Universe ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #090909;
    color: white;
    font-family: Georgia, serif;
    line-height: 1.8;
}

header {
    padding: 85px 20px;
    text-align: center;
    background: linear-gradient(135deg, #21170f, #090909);
    border-bottom: 1px solid #c49b50;
}

header h1 {
    color: #d9b66f;
    font-size: 38px;
    margin-bottom: 15px;
    animation: appear 2s ease;
}

header p {
    color: #f0c8d6;
}

nav {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 18px;
    padding: 18px 10px;
    background: #111;
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid #45351f;
}

nav a {
    color: #d9b66f;
    text-decoration: none;
    font-size: 13px;
    transition: 0.3s;
}

nav a:hover {
    color: #ff91b5;
}

section {
    max-width: 850px;
    margin: auto;
    padding: 55px 20px;
    text-align: center;
}

h2 {
    color: #d9b66f;
    margin-bottom: 25px;
}

.card {
    background: linear-gradient(145deg, #191919, #101010);
    border: 1px solid #594323;
    border-radius: 16px;
    padding: 25px;
    margin: 18px 0;
    transition: 0.4s;
}

.card:hover {
    border-color: #d9b66f;
    transform: translateY(-4px);
}

button {
    background: linear-gradient(135deg, #d9b66f, #a77b35);
    color: #090909;
    border: none;
    border-radius: 30px;
    padding: 13px 24px;
    margin: 12px 5px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #ffb6c9;
    transform: scale(1.05);
}

input {
    width: 85%;
    max-width: 280px;
    padding: 14px;
    border-radius: 10px;
    border: 1px solid #c49b50;
    background: #202020;
    color: white;
    margin: 12px;
    font-size: 16px;
}

.timeline {
    border-left: 2px solid #c49b50;
    text-align: left;
    max-width: 550px;
    margin: auto;
    padding-left: 25px;
}

.timeline-item {
    margin-bottom: 30px;
    position: relative;
}

.timeline-item::before {
    content: "♥";
    color: #ff91b5;
    position: absolute;
    left: -34px;
}

.timeline strong {
    color: #d9b66f;
}

#counter {
    font-size: 38px;
    color: #d9b66f;
    margin: 15px;
}

#message, #surprise, #secretResult {
    color: #ffb6c9;
    font-size: 18px;
    margin: 20px 0;
}

footer {
    text-align: center;
    padding: 35px 15px;
    border-top: 1px solid #594323;
    color: #aaa;
}

.heart {
    color: #ff91b5;
}

.hidden {
    display: none;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media(max-width: 500px) {
    header h1 {
        font-size: 29px;
    }

    nav {
        gap: 12px;
    }

    nav a {
        font-size: 12px;
    }

    #counter {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<header>
    <h1>Shelby's Universe ❤️</h1>
    <p>Un univers fait de souvenirs, d'amour et de rêves.</p>
    <p>Bienvenue dans notre petit monde. ✨</p>
</header>

<nav>
    <a href="#about">Accueil</a>
    <a href="#counterSection">Compteur</a>
    <a href="#story">Notre histoire</a>
    <a href="#messages">Messages</a>
    <a href="#souvenirs">Nos souvenirs</a>
    <a href="#surprises">Surprise</a>
    <a href="#secret">Secret</a>
</nav>

<section id="about">
    <h2>✨ Bienvenue dans notre univers</h2>

    <div class="card">
        <p>
            Certaines histoires ne sont pas écrites dans les livres.
            Elles se construisent avec des regards, des sourires,
            des souvenirs et des personnes qui deviennent spéciales.
        </p>

        <p class="heart">
            Voici un petit univers qui nous ressemble. ❤️
        </p>
    </div>
</section>

<section id="counterSection">
    <h2>❤️ Notre histoire en chiffres</h2>

    <div class="card">
        <p>Depuis le 10 juillet 2026...</p>

        <h1 id="counter">Calcul...</h1>

        <p>jours de souvenirs, de complicité et d'amour.</p>
    </div>
</section>

<section id="story">
    <h2>📖 Notre chronologie</h2>

    <div class="timeline">

        <div class="timeline-item">
            <strong>6 juillet 2026</strong>
            <p>Le départ de Port-au-Prince.</p>
        </div>

        <div class="timeline-item">
            <strong>7 juillet 2026</strong>
            <p>L'arrivée en province.</p>
        </div>

        <div class="timeline-item">
            <strong>10 juillet 2026 ❤️</strong>
            <p>
                Un moment particulier qui a marqué
                le début de notre histoire.
            </p>
        </div>

        <div class="timeline-item">
            <strong>À suivre...</strong>
            <p>
                Notre histoire continue de s'écrire,
                un jour après l'autre.
            </p>
        </div>

    </div>
</section>

<section id="messages">
    <h2>💌 Quelques mots pour toi</h2>

    <div class="card">
        <p id="message">
            Chaque clic cache un petit message...
        </p>

        <button onclick="newMessage()">
            Découvrir un message ❤️
        </button>
    </div>
</section>

<section id="souvenirs">
    <h2>❤️ Nos plus beaux souvenirs</h2>

    <div class="card">
        <h3 class="heart">10 juillet 2026 🥹</h3>
        <p>
            Yon jou ki te pote yon bèl chanjman.
            Yon rankont ki te vin tounen yon bèl istwa.
        </p>
    </div>

    <div class="card">
        <h3 class="heart">Nos premiers échanges 💌</h3>
        <p>
            Premye mesaj yo, premye konvèsasyon yo,
            ak ti moman ki te fè nou vin pi pwòch.
        </p>
    </div>

    <div class="card">
        <h3 class="heart">Des moments inoubliables ❤️</h3>
        <p>
            Gen moman ki pa bezwen foto pou yo rete
            grave nan memwa nou.
        </p>
    </div>

    <div class="card">
        <h3 class="heart">À écrire ensemble ✨</h3>
        <p>
            Pi bèl souvni nou yo poko fini.
            Gen anpil lòt bèl paj ki rete pou nou ekri.
        </p>
    </div>
</section>

<section id="surprises">
    <h2>🎁 Une petite surprise</h2>

    <div class="card">
        <p>
            Il y a des surprises qui ne se voient pas,
            mais qui se ressentent avec le cœur.
        </p>

        <button onclick="showSurprise()">
            Ouvrir ma surprise 🎁
        </button>

        <p id="surprise"></p>
    </div>
</section>

<section id="secret">
    <h2>🔐 Notre petit espace secret</h2>

    <div class="card">
        <p>
            Yon ti espas espesyal pou dekouvri
            yon mesaj ki kache.
        </p>

        <input
            type="password"
            id="secretCode"
            placeholder="Entre le code secret"
        >

        <br>

        <button onclick="checkCode()">
            Déverrouiller ❤️
        </button>

        <p id="secretResult"></p>
    </div>
</section>

<footer>
    <p>Créé avec <span class="heart">❤️</span> par Shelby.</p>
    <p>Shelby's Universe — Notre histoire, notre monde.</p>
    <p>© 2026</p>
</footer>

<script>

// COMPTEUR DE JOURS

function updateCounter() {
    const start = Date.UTC(2026, 6, 10);

    const now = new Date();

    const today = Date.UTC(
        now.getFullYear(),
        now.getMonth(),
        now.getDate()
    );

    const days = Math.floor(
        (today - start) / 86400000
    );

    document.getElementById("counter").textContent =
        days >= 0 ? days + " jours ❤️" : "Bientôt ❤️";
}

updateCounter();


// MESSAGES ALEATOIRES

const messages = [
    "Même les journées ordinaires deviennent spéciales avec toi. ❤️",
    "Tu es une belle partie de mes souvenirs préférés.",
    "Certaines personnes deviennent une évidence dans notre vie.",
    "Mon bonheur possède parfois ton sourire. 🥹",
    "Je veux continuer à construire de beaux souvenirs avec toi.",
    "Notre histoire mérite encore beaucoup de belles pages.",
    "Peu importe la distance, certaines personnes restent proches du cœur.",
    "Tu occupes une place que personne d'autre ne peut remplacer."
];

let previousMessage = -1;

function newMessage() {
    let random;

    do {
        random = Math.floor(Math.random() * messages.length);
    } while (random === previousMessage);

    previousMessage = random;

    document.getElementById("message").textContent =
        messages[random];
}


// BOITE SURPRISE

function showSurprise() {
    const surprise = document.getElementById("surprise");

    surprise.textContent =
        "Surprise ! ❤️ Peu importe les kilomètres, certains liens gardent toute leur beauté. Tu es une personne précieuse et notre histoire mérite encore de beaux chapitres. 🥹";
}


// ESPACE SECRET

function checkCode() {

    const code = document.getElementById("secretCode").value;

    const result = document.getElementById("secretResult");

    if (code === "1007") {

        result.textContent =
            "Bienvenue dans notre petit secret ! ❤️ Tu occupes une place spéciale dans cet univers.";

    } else {

        result.textContent =
            "Ce n'est pas le bon code. Essaie encore ! 💗";
    }
}

</script>

</body>
</html>
