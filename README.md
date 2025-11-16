# Myloveforyash
A small piece of my heart for yash 🩷
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>A Letter For You ✧</title>
<style>
    body {
        margin: 0;
        font-family: 'Poppins', sans-serif;
        background-color: #ffdce8;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
    }

    .envelope {
        width: 300px;
        height: 200px;
        background: #ffb6d9;
        border-radius: 10px;
        position: relative;
        cursor: pointer;
        transition: transform 1s ease-in-out;
        box-shadow: 0px 6px 20px rgba(0,0,0,0.15);
    }

    .flap {
        width: 100%;
        height: 100%;
        background: #ff9fc9;
        transform-origin: top;
        transition: transform 1s;
        border-radius: 10px;
        position: absolute;
        top: 0;
        z-index: 2;
    }

    .letter {
        width: 260px;
        height: 160px;
        background: white;
        padding: 15px;
        border-radius: 10px;
        position: absolute;
        top: 20px;
        left: 20px;
        transform: translateY(150px);
        transition: 1s;
        text-align: center;
        opacity: 0;
    }

    .letter img {
        width: 70px;
        margin-bottom: 10px;
    }

    .card {
        width: 300px;
        background: #fff;
        padding: 20px;
        border-radius: 15px;
        text-align: center;
        position: absolute;
        top: 120%;
        transition: 1s ease-out;
        opacity: 0;
        box-shadow: 0px 6px 20px rgba(0,0,0,0.15);
    }

    .card img {
        width: 120px;
        margin-bottom: 10px;
    }

    .open .flap {
        transform: rotateX(160deg);
    }

    .open .letter {
        transform: translateY(0);
        opacity: 1;
    }

    .open .card {
        top: 110%;
        opacity: 1;
    }

    .heart {
        position: absolute;
        font-size: 22px;
        animation: float 3s infinite;
        color: #ff5c96;
    }

    @keyframes float {
        0% { transform: translateY(0); opacity: 1; }
        100% { transform: translateY(-150px); opacity: 0; }
    }
</style>
</head>

<body>

<audio id="music" src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_bfa5b6b298.mp3?filename=cute-love-112193.mp3"></audio>

<div class="envelope" id="env">
    <div class="flap"></div>

    <div class="letter">
        <img src="https://pngimg.com/uploads/cat/cat_PNG50546.png">
        <h3>✧ A Letter For You ✧</h3>
        <p>My Dearest Kuchupuchu 💗<br><br>
        I'm sorry for the moments I hurt you.<br>
        You mean everything to me.</p>
    </div>
</div>

<div class="card" id="card">
    <img src="https://i.pinimg.com/originals/b4/47/d3/b447d3e8de52a3fbe77a09a03e353dd5.png">
    <h2>I love you Yash 💕</h2>
    <p>You make my world softer, prettier and happier.<br><br>
    Will you be mine forever?</p>
</div>

<script>
let env = document.getElementById("env");
let music = document.getElementById("music
