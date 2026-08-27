<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="theme-color" content="#08000d">

<title>Para Marcos ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
    background:#08000d;
}

body{
    width:100%;
    min-height:100vh;
    overflow-x:hidden;
    font-family:Georgia,"Times New Roman",serif;
    color:white;
    background:#08000d;
    -webkit-text-size-adjust:100%;
}

/* =========================
   FONDO
========================= */

.background{
    position:fixed;
    inset:0;
    z-index:-20;
    overflow:hidden;
    background:
        radial-gradient(circle at 15% 20%,rgba(150,20,120,.45),transparent 35%),
        radial-gradient(circle at 85% 75%,rgba(90,30,160,.4),transparent 38%),
        linear-gradient(145deg,#040006,#170017,#08000f);
}

.glow{
    position:absolute;
    width:430px;
    height:430px;
    border-radius:50%;
    filter:blur(90px);
    opacity:.22;
    animation:moveGlow 15s ease-in-out infinite alternate;
}

.glow.one{
    background:#ff1493;
    top:-180px;
    left:-160px;
}

.glow.two{
    background:#7b2cff;
    right:-170px;
    bottom:-180px;
    animation-delay:3s;
}

@keyframes moveGlow{
    from{
        transform:translate3d(0,0,0) scale(1);
    }
    to{
        transform:translate3d(70px,60px,0) scale(1.18);
    }
}

/* =========================
   ESTRELLAS
========================= */

.stars{
    position:fixed;
    inset:0;
    z-index:-10;
    pointer-events:none;
}

.star{
    position:absolute;
    border-radius:50%;
    background:white;
    animation:twinkle 2.5s ease-in-out infinite alternate;
}

@keyframes twinkle{
    from{
        opacity:.15;
        transform:scale(.7);
    }
    to{
        opacity:.9;
        transform:scale(1.4);
    }
}

/* =========================
   CORAZONES
========================= */

.heart{
    position:fixed;
    bottom:-50px;
    z-index:5;
    pointer-events:none;
    user-select:none;
    animation:floatHeart linear forwards;
    filter:drop-shadow(0 0 7px rgba(255,80,180,.8));
}

@keyframes floatHeart{
    0%{
        transform:translate3d(0,0,0) rotate(0) scale(.65);
        opacity:0;
    }

    12%{
        opacity:.9;
    }

    50%{
        transform:translate3d(15px,-50vh,0) rotate(12deg) scale(1);
    }

    100%{
        transform:translate3d(-20px,-115vh,0) rotate(-18deg) scale(.55);
        opacity:0;
    }
}

/* =========================
   CONTENEDOR
========================= */

.container{
    width:100%;
    max-width:1000px;
    margin:auto;
    padding:20px 18px 80px;
}

section{
    margin:55px 0;
}

/* =========================
   TARJETAS
========================= */

.card{
    background:linear-gradient(
        145deg,
        rgba(25,2,35,.78),
        rgba(10,0,18,.7)
    );

    border:1px solid rgba(255,120,190,.28);

    border-radius:30px;

    padding:38px 30px;

    backdrop-filter:blur(18px);
    -webkit-backdrop-filter:blur(18px);

    box-shadow:
        0 20px 70px rgba(0,0,0,.48),
        inset 0 0 35px rgba(255,80,170,.04);
}

/* =========================
   HERO
========================= */

.hero{
    min-height:calc(100vh - 30px);
    min-height:calc(100svh - 30px);

    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;

    text-align:center;

    padding:70px 5px 30px;
}

.top-heart{
    font-size:clamp(60px,18vw,100px);
    line-height:1;
    animation:heartbeat 1.5s ease-in-out infinite;
    filter:drop-shadow(0 0 25px rgba(255,70,170,.9));
}

@keyframes heartbeat{
    0%,100%{
        transform:scale(1);
    }

    15%{
        transform:scale(1.15);
    }

    30%{
        transform:scale(1);
    }

    45%{
        transform:scale(1.1);
    }
}

.hero h1{
    width:100%;
    font-size:clamp(48px,15vw,105px);
    line-height:1.05;
    margin:15px 0;

    background:linear-gradient(
        90deg,
        #fff,
        #ff9bce,
        #fff,
        #d895ff,
        #fff
    );

    background-size:300% auto;

    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;

    animation:titleGlow 6s linear infinite;
}

@keyframes titleGlow{
    0%{
        background-position:0 center;
    }

    100%{
        background-position:300% center;
    }
}

.hero h2{
    max-width:800px;
    font-size:clamp(21px,5vw,34px);
    line-height:1.3;
    font-weight:normal;
    color:#ffc5e5;
}

.hero p{
    max-width:680px;
    margin:20px auto 0;
    font-size:clamp(16px,4.2vw,20px);
    line-height:1.8;
    color:#f6ddec;
}

.scroll{
    margin-top:40px;
    color:#eeb7d8;
    font-size:14px;
    line-height:1.7;
    animation:bounce 2s infinite;
    opacity:.8;
}

@keyframes bounce{
    0%,100%{
        transform:translateY(0);
    }

    50%{
        transform:translateY(9px);
    }
}

/* =========================
   MÚSICA
========================= */

.music-button{
    position:fixed;
    top:max(15px,env(safe-area-inset-top));
    right:max(15px,env(safe-area-inset-right));

    z-index:10000;

    border:1px solid rgba(255,140,210,.45);

    background:rgba(20,0,30,.86);

    color:white;

    padding:11px 15px;

    min-height:44px;

    border-radius:50px;

    font-family:inherit;

    cursor:pointer;

    backdrop-filter:blur(14px);
    -webkit-backdrop-filter:blur(14px);

    box-shadow:0 5px 25px rgba(255,50,160,.2);

    -webkit-tap-highlight-color:transparent;
}

.music-button:active{
    transform:scale(.96);
}

/* =========================
   TÍTULOS
========================= */

.title{
    text-align:center;

    font-size:clamp(28px,7vw,48px);

    line-height:1.2;

    margin-bottom:22px;

    color:#ffc0e2;

    text-shadow:0 0 20px rgba(255,70,170,.5);
}

.subtitle{
    text-align:center;

    color:#e9bdd8;

    font-size:clamp(15px,4vw,18px);

    line-height:1.6;

    margin-bottom:30px;
}

/* =========================
   CONTADOR
========================= */

.countdown{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:13px;
}

.time{
    padding:20px 8px;

    border-radius:20px;

    background:rgba(0,0,0,.28);

    border:1px solid rgba(255,100,180,.25);

    text-align:center;
}

.time-number{
    display:block;

    font-size:clamp(28px,7vw,55px);

    line-height:1.1;

    font-weight:bold;

    color:#ff94c9;

    text-shadow:0 0 18px rgba(255,79,163,.8);
}

.time-label{
    display:block;

    margin-top:8px;

    font-size:10px;

    letter-spacing:1.5px;

    color:#eab9d7;

    opacity:.8;
}

/* =========================
   CARTA
========================= */

.letter{
    font-size:clamp(16px,4.2vw,19px);
    line-height:1.9;
}

.letter p{
    margin-bottom:20px;
}

.letter .intro{
    color:#ff9ccc;
    font-size:clamp(20px,5vw,25px);
    line-height:1.5;
}

.letter strong{
    color:#ffd0e6;
}

.quote{
    margin:30px 0;

    padding:20px 20px 20px 22px;

    border-left:3px solid #ff6eaf;

    background:rgba(255,60,160,.055);

    border-radius:0 18px 18px 0;

    font-style:italic;

    color:#ffc1df;

    font-size:clamp(17px,4.5vw,21px);

    line-height:1.7;
}

/* =========================
   PROMESAS
========================= */

.promises{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:13px;
}

.promise{
    text-align:center;

    padding:24px 12px;

    border-radius:22px;

    border:1px solid rgba(255,100,180,.22);

    background:rgba(255,255,255,.035);

    transition:.35s;
}

.promise-icon{
    font-size:40px;
    margin-bottom:12px;
}

.promise h3{
    color:#ffabd3;
    margin-bottom:8px;
    font-size:18px;
}

.promise p{
    font-size:14px;
    line-height:1.5;
    color:#efd8e6;
    opacity:.85;
}

/* =========================
   RECUERDOS
========================= */

.memory{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:18px;
}

.memory-box{
    min-height:190px;

    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;

    text-align:center;

    border-radius:25px;

    padding:25px;

    background:linear-gradient(
        145deg,
        rgba(255,90,170,.11),
        rgba(120,50,180,.08)
    );

    border:1px solid rgba(255,120,190,.22);
}

.memory-box span{
    font-size:45px;
    margin-bottom:14px;
}

.memory-box h3{
    color:#ffc0df;
    margin-bottom:10px;
}

.memory-box p{
    font-size:15px;
    line-height:1.5;
    color:#ead7e4;
    opacity:.85;
}

/* =========================
   SORPRESA
========================= */

.surprise{
    text-align:center;
}

.surprise-button{
    border:none;

    padding:16px 28px;

    min-height:52px;

    border-radius:50px;

    color:white;

    font-family:inherit;

    font-size:17px;

    font-weight:bold;

    cursor:pointer;

    background:linear-gradient(
        135deg,
        #ff3f9f,
        #9f3cff
    );

    box-shadow:0 10px 35px rgba(255,50,160,.35);

    transition:.25s;

    -webkit-tap-highlight-color:transparent;
}

.surprise-button:active{
    transform:scale(.95);
}

.hidden-message{
    display:none;
    margin-top:30px;
    animation:appear .8s ease;
}

.hidden-message.show{
    display:block;
}

@keyframes appear{
    from{
        opacity:0;
        transform:translateY(20px) scale(.97);
    }

    to{
        opacity:1;
        transform:translateY(0) scale(1);
    }
}

/* =========================
   FINAL
========================= */

.final{
    text-align:center;
    padding:65px 15px 80px;
}

.final-heart{
    font-size:clamp(65px,18vw,100px);
    animation:heartbeat 1.5s infinite;
}

.final h2{
    font-size:clamp(32px,8vw,60px);
    line-height:1.2;
    color:#ffabd5;
    margin:20px 0;
}

.final p{
    font-size:clamp(17px,4.5vw,21px);
    line-height:1.8;
    color:#f4d9e8;
}

.signature{
    margin-top:30px;
    color:#ff9dcc;
    font-size:24px;
    line-height:1.6;
    font-style:italic;
}

/* =========================
   CONFETI
========================= */

.confetti{
    position:fixed;
    width:7px;
    height:13px;
    top:-20px;
    z-index:99999;
    pointer-events:none;
    border-radius:2px;
    animation:confettiFall linear forwards;
}

@keyframes confettiFall{
    to{
        transform:
            translate3d(0,110vh,0)
            rotate(720deg);
        opacity:0;
    }
}

/* =========================
   REVEAL
========================= */

.reveal{
    opacity:0;
    transform:translateY(35px);
    transition:
        opacity .9s ease,
        transform .9s ease;
}

.reveal.visible{
    opacity:1;
    transform:translateY(0);
}

/* =========================
   TABLET
========================= */

@media(max-width:850px){

    .promises{
        grid-template-columns:repeat(2,1fr);
    }

    .memory{
        grid-template-columns:1fr;
    }
}

/* =========================
   MÓVIL
========================= */

@media(max-width:600px){

    .container{
        padding:15px 12px 60px;
    }

    section{
        margin:38px 0;
    }

    .card{
        padding:28px 17px;
        border-radius:25px;
    }

    .countdown{
        grid-template-columns:repeat(2,1fr);
        gap:10px;
    }

    .time{
        padding:18px 5px;
    }

    .promises{
        grid-template-columns:repeat(2,1fr);
        gap:10px;
    }

    .promise{
        padding:20px 9px;
    }

    .promise-icon{
        font-size:34px;
    }

    .promise h3{
        font-size:16px;
    }

    .promise p{
        font-size:13px;
    }

    .music-button{
        font-size:12px;
        padding:9px 12px;
        min-height:40px;
    }
}

/* =========================
   TELÉFONOS PEQUEÑOS
========================= */

@media(max-width:380px){

    .container{
        padding-left:10px;
        padding-right:10px;
    }

    .card{
        padding:24px 15px;
    }

    .promises{
        grid-template-columns:1fr;
    }

    .hero h1{
        font-size:47px;
    }

    .hero h2{
        font-size:20px;
    }

    .letter{
        font-size:16px;
    }
}

</style>
</head>

<body>

<div class="background">
    <div class="glow one"></div>
    <div class="glow two"></div>
</div>

<div class="stars" id="stars"></div>

<button
    class="music-button"
    id="musicButton"
    type="button">
    🎵 Activar música
</button>

<div class="container">

<!-- =========================
     INICIO
========================= -->

<section class="hero">

    <div class="top-heart">❤️</div>

    <h1>Para Marcos</h1>

    <h2>
        Mi persona favorita en este mundo 💕
    </h2>

    <p>
        Hice este pequeño rincón solamente para ti.
        Porque algunas personas merecen mucho más
        que un simple "feliz cumpleaños".
    </p>

    <p>
        Merecen que les recuerden cuánto significan.
        Y tú significas muchísimo para mí.
    </p>

    <div class="scroll">
        ↓ Baja despacito... ↓<br>
        Hay algo especial esperándote ❤️
    </div>

</section>


<!-- =========================
     CONTADOR
========================= -->

<section class="card reveal">

    <h2 class="title">
        🎂 Falta poquito para tu día
    </h2>

    <p class="subtitle">
        7 de septiembre de 2026 ❤️
    </p>

    <div class="countdown">

        <div class="time">
            <span class="time-number" id="days">0</span>
            <span class="time-label">DÍAS</span>
        </div>

        <div class="time">
            <span class="time-number" id="hours">0</span>
            <span class="time-label">HORAS</span>
        </div>

        <div class="time">
            <span class="time-number" id="minutes">0</span>
            <span class="time-label">MINUTOS</span>
        </div>

        <div class="time">
            <span class="time-number" id="seconds">0</span>
            <span class="time-label">SEGUNDOS</span>
        </div>

    </div>

    <p
        class="subtitle"
        style="margin-top:25px;margin-bottom:0;">

        🎁 Pronto tendrás lo que tanto quieres...
        y quizás alguna sorpresa más. ❤️

    </p>

</section>


<!-- =========================
     CARTA
========================= -->

<section class="card letter reveal">

    <h2 class="title">
        💌 Una carta para ti
    </h2>

    <p class="intro">
        Mi amor, mi esposo, mi persona favorita...
    </p>

    <p>
        No sé exactamente en qué momento te convertiste
        en una parte tan importante de mi vida, pero sé que
        desde que llegaste muchas cosas cambiaron para mí.
    </p>

    <p>
        Hoy quiero aprovechar tu cumpleaños para decirte
        algo que quizás no digo todas las veces que debería:
        <strong>
            te quiero muchísimo y estoy muy feliz
            de tenerte en mi vida.
        </strong>
    </p>

    <p>
        Hemos tenido momentos increíbles, momentos difíciles,
        momentos en los que hemos reído hasta que nos dolía
        la barriga y otros en los que simplemente necesitábamos
        estar ahí el uno para el otro.
    </p>

    <div class="quote">
        "Entre todas las personas que existen
        en este mundo, tuve la suerte de encontrarte
        a ti." ❤️
    </div>

    <p>
        Me encanta poder llamarte mi esposo.
        Me encanta saber que existe alguien al otro lado
        con quien puedo compartir mis pensamientos,
        mis sueños, mis tonterías, mis alegrías y mis miedos.
    </p>

    <p>
        Y aunque la distancia pueda hacer que algunas veces
        te eche muchísimo de menos, nunca ha conseguido
        hacer que te sienta lejos de mi corazón.
    </p>

    <p>
        Quiero seguir viviendo cosas contigo.
        Quiero más llamadas, más risas, más abrazos,
        más noches hablando de cualquier cosa,
        más viajes, más fotografías, más recuerdos
        y más momentos que algún día podamos mirar
        y decir:
        <strong>
            "Mira todo lo que hemos vivido juntos".
        </strong>
    </p>

    <p>
        Quiero estar para ti cuando todo vaya bien,
        pero también cuando las cosas se pongan difíciles.
        Quiero celebrar tus victorias contigo y ayudarte
        a levantarte cuando algo no salga como esperabas.
    </p>

    <p>
        No quiero prometerte una vida perfecta,
        porque sé que nadie puede prometer eso.
        Pero sí puedo prometerte que mientras esté a tu lado,
        voy a intentar hacerte sentir querido,
        acompañado y especial.
    </p>

    <div class="quote">
        Tú no eres solamente alguien a quien amo.
        Eres alguien con quien quiero seguir construyendo
        recuerdos. 💗
    </div>

    <p>
        Así que cuando llegue el 7 de septiembre,
        quiero que sonrías.
        Quiero que recuerdes que hay alguien que pensó
        en ti y quiso crear algo especial solamente
        para hacerte feliz.
    </p>

    <p>
        Feliz cumpleaños adelantado, Marcos.
        Espero que este nuevo año de tu vida te traiga
        muchísimas cosas bonitas.
    </p>

    <p>
        Y espero poder estar presente en muchas de ellas.
    </p>

    <p style="
        text-align:right;
        color:#ff9dcc;
        font-size:23px;">

        Con todo mi amor,<br>
        Samuel ❤️

    </p>

</section>


<!-- =========================
     PROMESAS
========================= -->

<section class="reveal">

    <h2 class="title">
        🫶 Lo que quiero para nosotros
    </h2>

    <div class="promises">

        <div class="promise">
            <div class="promise-icon">❤️</div>
            <h3>Amarte</h3>
            <p>
                Seguir queriéndote cada día
                un poquito más.
            </p>
        </div>

        <div class="promise">
            <div class="promise-icon">🤝</div>
            <h3>Apoyarte</h3>
            <p>
                Estar contigo en tus sueños,
                metas y proyectos.
            </p>
        </div>

        <div class="promise">
            <div class="promise-icon">🛡️</div>
            <h3>Cuidarte</h3>
            <p>
                Ser siempre un lugar donde
                puedas sentirte seguro.
            </p>
        </div>

        <div class="promise">
            <div class="promise-icon">♾️</div>
            <h3>Acompañarte</h3>
            <p>
                Vivir contigo todas las aventuras
                que nos esperan.
            </p>
        </div>

        <div class="promise">
            <div class="promise-icon">😊</div>
            <h3>Hacerte feliz</h3>
            <p>
                Porque tu sonrisa significa
                muchísimo para mí.
            </p>
        </div>

    </div>

</section>


<!-- =========================
     FUTURO
========================= -->

<section class="reveal">

    <h2 class="title">
        ✨ Cosas que quiero vivir contigo
    </h2>

    <div class="memory">

        <div class="memory-box">
            <span>🌎</span>

            <h3>
                Viajar juntos
            </h3>

            <p>
                Conocer lugares nuevos,
                perdernos por ciudades
                y crear recuerdos.
            </p>
        </div>

        <div class="memory-box">
            <span>📸</span>

            <h3>
                Más recuerdos
            </h3>

            <p>
                Tener tantas fotografías
                que algún día no sepamos
                cuál escoger.
            </p>
        </div>

        <div class="memory-box">
            <span>🏠</span>

            <h3>
                Un futuro juntos
            </h3>

            <p>
                Seguir construyendo poco a poco
                esa vida que soñamos.
            </p>
        </div>

    </div>

</section>


<!-- =========================
     SORPRESA
========================= -->

<section class="card surprise reveal">

    <h2 class="title">
        🎁 Hay algo más...
    </h2>

    <p class="subtitle">
        Pero tendrás que tocar el botón.
    </p>

    <button
        class="surprise-button"
        id="surpriseButton"
        type="button">

        💝 Abrir sorpresa

    </button>

    <div
        class="hidden-message"
        id="surprise">

        <h2 style="
            color:#ff9dcd;
            margin-bottom:20px;">

            ❤️ Marcos...

        </h2>

        <p style="
            font-size:20px;
            line-height:1.8;">

            Si llegaste hasta aquí,
            quiero que sepas que todo esto
            lo hice pensando en ti.

        </p>

        <br>

        <p style="
            font-size:20px;
            line-height:1.8;
            color:#ffc6e2;">

            No importa cuántos kilómetros haya
            entre nosotros, ni cuántos días
            tengamos que esperar.

        </p>

        <br>

        <p style="
            font-size:25px;
            color:#ff8fc5;">

            Te elegiría otra vez. ❤️

        </p>

        <br>

        <p>
            Hoy, mañana y cada día que venga.
        </p>

    </div>

</section>


<!-- =========================
     FINAL
========================= -->

<section class="final reveal">

    <div class="final-heart">
        ❤️
    </div>

    <h2>
        Feliz cumpleaños, Marcos
    </h2>

    <p>
        Gracias por existir.
    </p>

    <p>
        Gracias por llegar a mi vida.
    </p>

    <p>
        Gracias por ser tú.
    </p>

    <p style="margin-top:30px;">

        Te amo hoy.<br>
        Te amaré mañana.<br>
        Y espero seguir diciéndotelo
        durante muchísimos cumpleaños más.

    </p>

    <div class="signature">

        Con todo mi amor,<br>
        Samuel ❤️

    </div>

</section>

</div>


<script>

/* =========================================================
   ESTRELLAS
========================================================= */

const starsContainer =
    document.getElementById("stars");

const smallScreen =
    window.matchMedia("(max-width:600px)").matches;

const starCount =
    smallScreen ? 75 : 120;

for(let i=0;i<starCount;i++){

    const star =
        document.createElement("div");

    star.className="star";

    const size =
        Math.random()*2+1;

    star.style.width=size+"px";
    star.style.height=size+"px";

    star.style.left =
        Math.random()*100+"vw";

    star.style.top =
        Math.random()*100+"vh";

    star.style.animationDelay =
        Math.random()*3+"s";

    starsContainer.appendChild(star);
}


/* =========================================================
   CORAZONES
========================================================= */

const heartTypes=[
    "❤️",
    "💕",
    "💗",
    "💖",
    "💘",
    "💓",
    "💞"
];

function createHeart(){

    const heart =
        document.createElement("div");

    heart.className="heart";

    heart.textContent =
        heartTypes[
            Math.floor(
                Math.random()*heartTypes.length
            )
        ];

    heart.style.left =
        Math.random()*100+"vw";

    heart.style.fontSize =
        (14+Math.random()*25)+"px";

    const duration =
        6+Math.random()*6;

    heart.style.animationDuration =
        duration+"s";

    document.body.appendChild(heart);

    setTimeout(
        ()=>heart.remove(),
        (duration+1)*1000
    );
}

setInterval(
    createHeart,
    smallScreen ? 1100 : 750
);


/* =========================================================
   CONTADOR AL 7 DE SEPTIEMBRE
========================================================= */

const birthday =
    new Date("2026-09-07T00:00:00");

let birthdayDone=false;

function updateCountdown(){

    const now =
        new Date();

    const difference =
        birthday.getTime() -
        now.getTime();

    const days =
        document.getElementById("days");

    const hours =
        document.getElementById("hours");

    const minutes =
        document.getElementById("minutes");

    const seconds =
        document.getElementById("seconds");


    /* Cuando llegue el cumpleaños */

    if(difference<=0){

        days.textContent="0";
        hours.textContent="0";
        minutes.textContent="0";
        seconds.textContent="0";

        if(!birthdayDone){

            birthdayDone=true;

            document.querySelector(
                ".countdown"
            ).innerHTML=`

                <div style="
                    grid-column:1/-1;
                    text-align:center;
                    color:#ff9dcc;
                    font-size:clamp(22px,6vw,34px);
                    line-height:1.5;
                    padding:25px 5px;
                ">

                    🎂❤️<br>
                    ¡HOY ES TU CUMPLEAÑOS!<br>
                    ❤️🎂

                </div>

            `;

            birthdayCelebration();
        }

        return;
    }


    const totalSeconds =
        Math.floor(
            difference/1000
        );


    const dayValue =
        Math.floor(
            totalSeconds/86400
        );


    const hourValue =
        Math.floor(
            (totalSeconds%86400)/3600
        );


    const minuteValue =
        Math.floor(
            (totalSeconds%3600)/60
        );


    const secondValue =
        totalSeconds%60;


    days.textContent =
        dayValue;

    hours.textContent =
        String(hourValue)
        .padStart(2,"0");

    minutes.textContent =
        String(minuteValue)
        .padStart(2,"0");

    seconds.textContent =
        String(secondValue)
        .padStart(2,"0");
}

updateCountdown();

setInterval(
    updateCountdown,
    1000
);


/* =========================================================
   ANIMACIONES AL BAJAR
========================================================= */

const revealElements =
    document.querySelectorAll(".reveal");

if("IntersectionObserver" in window){

    const observer =
        new IntersectionObserver(
            entries=>{

                entries.forEach(
                    entry=>{

                        if(entry.isIntersecting){

                            entry.target
                                .classList
                                .add("visible");

                            observer.unobserve(
                                entry.target
                            );
                        }

                    }
                );

            },
            {
                threshold:.12
            }
        );

    revealElements.forEach(
        element =>
            observer.observe(element)
    );

}else{

    revealElements.forEach(
        element =>
            element.classList.add("visible")
    );
}


/* =========================================================
   SORPRESA
========================================================= */

const surpriseButton =
    document.getElementById(
        "surpriseButton"
    );

const surprise =
    document.getElementById(
        "surprise"
    );

surpriseButton.addEventListener(
    "click",
    ()=>{

        surprise.classList.add("show");

        surpriseButton.textContent =
            "❤️ Te amo, Marcos ❤️";

        createConfetti(
            smallScreen ? 55 : 85
        );

        createHeartExplosion();

    }
);


/* =========================================================
   EXPLOSIÓN DE CORAZONES
========================================================= */

function createHeartExplosion(){

    const amount =
        smallScreen ? 22 : 35;

    for(let i=0;i<amount;i++){

        setTimeout(
            ()=>{

                const heart =
                    document.createElement("div");

                heart.textContent =
                    heartTypes[
                        Math.floor(
                            Math.random()*
                            heartTypes.length
                        )
                    ];

                heart.style.position="fixed";
                heart.style.left="50%";
                heart.style.top="50%";
                heart.style.zIndex="99999";
                heart.style.pointerEvents="none";

                heart.style.fontSize =
                    (18+Math.random()*25)+"px";

                document.body.appendChild(heart);


                const angle =
                    Math.random()*
                    Math.PI*2;

                const distance =
                    80+
                    Math.random()*280;

                const x =
                    Math.cos(angle)*
                    distance;

                const y =
                    Math.sin(angle)*
                    distance;


                if(
                    typeof heart.animate ===
                    "function"
                ){

                    const animation =
                        heart.animate(
                            [
                                {
                                    transform:
                                        "translate(-50%,-50%) scale(0)",
                                    opacity:1
                                },

                                {
                                    transform:
                                        `translate(
                                            calc(-50% + ${x}px),
                                            calc(-50% + ${y}px)
                                        )
                                        scale(1.4)`,
                                    opacity:0
                                }
                            ],
                            {
                                duration:
                                    1000+
                                    Math.random()*700,

                                easing:
                                    "cubic-bezier(.17,.67,.32,1.3)",

                                fill:"forwards"
                            }
                        );

                    animation.onfinish =
                        ()=>heart.remove();

                }else{

                    heart.remove();

                }

            },
            i*35
        );
    }
}


/* =========================================================
   CONFETI
========================================================= */

function createConfetti(amount){

    for(let i=0;i<amount;i++){

        const piece =
            document.createElement("div");

        piece.className="confetti";

        piece.style.left =
            Math.random()*100+"vw";

        piece.style.animationDuration =
            (2+Math.random()*3.5)+"s";

        piece.style.background =
            `hsl(
                ${Math.random()*360},
                90%,
                70%
            )`;

        piece.style.transform =
            `rotate(
                ${Math.random()*360}deg
            )`;

        document.body.appendChild(piece);

        setTimeout(
            ()=>piece.remove(),
            7000
        );
    }
}


/* =========================================================
   CELEBRACIÓN
========================================================= */

function birthdayCelebration(){

    createConfetti(
        smallScreen ? 90 : 150
    );

    createHeartExplosion();
}


/* =========================================================
   MÚSICA
========================================================= */

let audioContext=null;
let musicPlaying=false;
let musicTimer=null;
let currentNote=0;

const notes=[
    261.63,
    329.63,
    392.00,
    329.63,
    293.66,
    349.23,
    440.00,
    349.23
];


async function startMusic(){

    if(musicPlaying){
        return;
    }

    try{

        const AudioContext =
            window.AudioContext ||
            window.webkitAudioContext;

        if(!AudioContext){

            alert(
                "Tu navegador no permite reproducir música."
            );

            return;
        }


        if(!audioContext){

            audioContext =
                new AudioContext();

        }


        if(
            audioContext.state ===
            "suspended"
        ){

            await audioContext.resume();

        }


        musicPlaying=true;
        currentNote=0;

        document.getElementById(
            "musicButton"
        ).textContent =
            "🔇 Apagar música";

        playNote();

    }catch(error){

        console.log(
            "Error de audio:",
            error
        );

        musicPlaying=false;
    }
}


function playNote(){

    if(
        !musicPlaying ||
        !audioContext
    ){
        return;
    }


    const oscillator =
        audioContext.createOscillator();

    const gain =
        audioContext.createGain();


    oscillator.type="sine";

    oscillator.frequency.value =
        notes[currentNote];


    const now =
        audioContext.currentTime;


    gain.gain.setValueAtTime(
        0,
        now
    );

    gain.gain.linearRampToValueAtTime(
        .035,
        now+.08
    );

    gain.gain.exponentialRampToValueAtTime(
        .001,
        now+1.05
    );


    oscillator.connect(gain);

    gain.connect(
        audioContext.destination
    );


    oscillator.start(now);

    oscillator.stop(
        now+1.15
    );


    currentNote =
        (currentNote+1)%
        notes.length;


    musicTimer =
        setTimeout(
            playNote,
            850
        );
}


async function stopMusic(){

    musicPlaying=false;

    clearTimeout(
        musicTimer
    );

    musicTimer=null;


    if(audioContext){

        try{

            await audioContext.close();

        }catch(error){

            console.log(error);

        }

        audioContext=null;
    }


    document.getElementById(
        "musicButton"
    ).textContent =
        "🎵 Activar música";
}


document.getElementById(
    "musicButton"
).addEventListener(
    "click",
    async ()=>{

        if(musicPlaying){

            await stopMusic();

        }else{

            await startMusic();

        }

    }
);


/* =========================================================
   EFECTO AL ABRIR
========================================================= */

window.addEventListener(
    "load",
    ()=>{

        setTimeout(
            ()=>{
                createHeartExplosion();
            },
            700
        );

    }
);

</script>

</body>
</html>