
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Selma ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #1a1029, #44213d, #171b35);
    color: white;
}

/* CARD */
.card {
    width: 88%;
    max-width: 380px;
    padding: 35px 25px;
    text-align: center;
    background: rgba(255,255,255,0.09);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 25px;
    backdrop-filter: blur(15px);
    box-shadow: 0 10px 40px rgba(0,0,0,0.3);
    z-index: 2;
}

/* PROFIL */
.profile {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    margin: auto;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 45px;
    background: linear-gradient(135deg, #ffb6d5, #c77dff);
    box-shadow: 0 0 25px #ff91bd;
    animation: detak 1.5s infinite;
}

h1 {
    margin: 18px 0 10px;
    color: #ffb6d5;
    font-size: 27px;
}

p {
    font-size: 15px;
    line-height: 1.8;
    color: #fceaf3;
}

/* INPUT */
input {
    width: 100%;
    margin-top: 25px;
    padding: 14px;
    border: 1px solid #ffb6d5;
    border-radius: 30px;
    outline: none;
    text-align: center;
    font-size: 18px;
    letter-spacing: 8px;
    color: white;
    background: rgba(255,255,255,0.1);
}

input::placeholder {
    color: #eac5d7;
    letter-spacing: 2px;
    font-size: 13px;
}

/* BUTTON */
button {
    width: 100%;
    margin-top: 18px;
    padding: 13px;
    border: none;
    border-radius: 30px;
    background: #ff91bd;
    color: white;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
}

button:active {
    transform: scale(0.95);
}

#error {
    color: #ff8d9b;
    margin-top: 15px;
    display: none;
}

/* HALAMAN */
#halamanUtama {
    display: none;
    opacity: 0;
}

/* TRANSISI KELUAR */
.fadeOut {
    animation: keluar 0.8s ease forwards;
}

@keyframes keluar {
    to {
        opacity: 0;
        transform: scale(0.75) translateY(-30px);
        filter: blur(12px);
    }
}

/* TRANSISI MASUK */
.fadeIn {
    display: block !important;
    animation: masuk 1.3s ease forwards;
}

@keyframes masuk {
    from {
        opacity: 0;
        transform: scale(0.7) translateY(40px);
        filter: blur(12px);
    }
    to {
        opacity: 1;
        transform: scale(1) translateY(0);
        filter: blur(0);
    }
}

/* ANIMASI HATI */
.heart {
    font-size: 55px;
    animation: detak 1.2s infinite;
}

@keyframes detak {
    50% { transform: scale(1.2); }
}

#pesan {
    display: none;
    margin-top: 20px;
    color: #ffc5dc;
    animation: masuk 1s ease;
}

/* HATI TERBANG */
.bubble {
    position: fixed;
    bottom: -30px;
    color: #ff9fc9;
    animation: terbang linear forwards;
    opacity: 0.6;
    pointer-events: none;
    z-index: 1;
}

@keyframes terbang {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

/* CAHAYA TRANSISI */
.flash {
    position: fixed;
    inset: 0;
    background: #ffc5dc;
    opacity: 0;
    pointer-events: none;
    z-index: 5;
}

.flash.active {
    animation: cahaya 0.9s ease;
}

@keyframes cahaya {
    0% { opacity: 0; }
    40% { opacity: 0.35; }
    100% { opacity: 0; }
}
</style>
</head>

<body>

<div class="flash" id="flash"></div>

<!-- HALAMAN PASSWORD -->
<div class="card" id="login">

    <div class="profile">💗</div>

    <h1>Hallo, Selma!</h1>

    <p>
        Ada sesuatu yang ingin aku tunjukkan
        buat kamu.
        <br>
        Tapi sebelum masuk halaman utama,
        masukan kata sandi dulu yaa.
    </p>

    <input
        type="password"
        id="password"
        placeholder="Masukkan password"
        maxlength="4"
    >

    <button onclick="masuk()">
        Masuk ❤️
    </button>

    <p id="error">
        Upss, kata sandinya salah.
        Coba lagi yaa!
    </p>

</div>


<!-- HALAMAN UTAMA -->
<div class="card" id="halamanUtama">

    <div class="heart">💗</div>

    <h1>Selamat Siang, Selma!</h1>

    <p>
        Semoga hari ini, besok, dan seterusnya
        kamu tetep bahagia yaa.
        <br><br>
        Semesta selalu pengen liat kamu
        tersenyum terus hehee.
        <br><br>
        <span style="color:#ff9fc9;">
            I hope you always happy <3
        </span>
    </p>

    <button onclick="tampilPesan()">
        Klik di sini 💌
    </button>

    <div id="pesan">
        Jangan lupa tersenyum hari ini yaa!
        <br>
        Kamu pantas mendapatkan banyak kebahagiaan ❤️
    </div>

</div>


<script>

// PASSWORD
function masuk() {

    const password =
    document.getElementById("password").value;

    const login =
    document.getElementById("login");

    const utama =
    document.getElementById("halamanUtama");

    const error =
    document.getElementById("error");

    const flash =
    document.getElementById("flash");

    if (password === "7726") {

        error.style.display = "none";

        login.classList.add("fadeOut");
        flash.classList.add("active");

        setTimeout(() => {

            login.style.display = "none";

            utama.classList.add("fadeIn");

        }, 800);

    } else {

        error.style.display = "block";

    }
}

// ENTER UNTUK LOGIN
document.getElementById("password")
.addEventListener("keypress", function(e) {

    if (e.key === "Enter") {
        masuk();
    }

});

// PESAN TAMBAHAN
function tampilPesan() {

    document.getElementById("pesan")
    .style.display = "block";

}

// ANIMASI HATI
function buatHati() {

    const hati = document.createElement("div");

    hati.className = "bubble";
    hati.innerHTML = "♥";

    hati.style.left =
    Math.random() * 100 + "vw";

    hati.style.fontSize =
    (15 + Math.random() * 25) + "px";

    hati.style.animationDuration =
    (4 + Math.random() * 5) + "s";

    document.body.appendChild(hati);

    setTimeout(() => {
        hati.remove();
    }, 9000);

}

setInterval(buatHati, 500);

</script>

</body>
</html>
