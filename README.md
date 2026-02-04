# fuu
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>For Fuu ❤️</title>
  <style>
    :root {
      --primary: #ff4d6d;
      --secondary: #ff85a1;
      --bg: #fff0f3;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    /* Floating background hearts */
    .bg-heart {
      position: absolute;
      color: rgba(255, 77, 109, 0.2);
      user-select: none;
      z-index: 0;
      animation: floatBackground 10s linear infinite;
    }

    @keyframes floatBackground {
      0% { transform: translateY(100vh) rotate(0deg); opacity: 1; }
      100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
    }

    .card {
      background: white;
      padding: 40px;
      border-radius: 30px;
      box-shadow: 0 20px 50px rgba(255, 77, 109, 0.15);
      text-align: center;
      max-width: 350px;
      width: 90%;
      z-index: 10;
      transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    h1 { color: var(--primary); margin-bottom: 10px; }
    p { color: #555; line-height: 1.6; font-size: 1.1rem; }

    .btn-container {
      margin-top: 30px;
      display: flex;
      justify-content: center;
      gap: 15px;
      position: relative;
    }

    button {
      padding: 12px 30px;
      font-size: 1rem;
      font-weight: bold;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      transition: 0.3s;
    }

    #yesBtn {
      background: var(--primary);
      color: white;
      box-shadow: 0 4px 15px rgba(255, 77, 109, 0.4);
    }

    #yesBtn:hover { transform: scale(1.1); background: #e63958; }

    #noBtn {
      background: #eee;
      color: #999;
      position: relative;
    }

    #message { display: none; }
    
    .cat-img {
      width: 150px;
      border-radius: 20px;
      margin-bottom: 20px;
      display: none;
    }

    .pop-heart {
      position: fixed;
      pointer-events: none;
      z-index: 100;
      animation: heartPop 1s ease-out forwards;
    }

    @keyframes heartPop {
      0% { transform: scale(0); opacity: 1; }
      100% { transform: translateY(-100px) scale(1.5); opacity: 0; }
    }
  </style>
</head>
<body>

  <div id="bg"></div>

  <div class="card" id="mainCard">
    <div id="questionArea">
      <img id="mainCat" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHYxcDlzZ3RndW14eXp6Z3ZueXp6Z3ZueXp6Z3ZueXp6Z3ZueCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/cLS1cfxvGOPVpf9g3y/giphy.gif" style="width:120px; display:block; margin: 0 auto 15px;" alt="Cute Cat">
      <h1>Fuu ❤️</h1>
      <p>Do you love me?</p>
      <div class="btn-container">
        <button id="yesBtn" onclick="celebrate()">YES 💖</button>
        <button id="noBtn" onmouseover="moveNo()" onclick="moveNo()">NO 😿</button>
      </div>
    </div>

    <div id="message">
      <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHYxcDlzZ3RndW14eXp6Z3ZueXp6Z3ZueXp6Z3ZueXp6Z3ZueCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/MDJ9IbxxvDUQM/giphy.gif" class="cat-img" id="finalCat" style="display:inline-block;">
      <h1>I'm Sorry... 🤍</h1>
      <p>
        I never meant to hurt you. Sometimes I get overwhelmed because I care so much, but you are the most important person to me.
      </p>
      <p><strong>I love you deeply.</strong></p>
    </div>
  </div>

  <script>
    // Create background hearts
    const bg = document.getElementById('bg');
    for (let i = 0; i < 15; i++) {
      const h = document.createElement('div');
      h.className = 'bg-heart';
      h.innerHTML = '❤️';
      h.style.left = Math.random() * 100 + 'vw';
      h.style.fontSize = (Math.random() * 20 + 10) + 'px';
      h.style.animationDelay = Math.random() * 10 + 's';
      bg.appendChild(h);
    }

    function moveNo() {
      const btn = document.getElementById('noBtn');
      const x = Math.random() * (window.innerWidth - btn.offsetWidth);
      const y = Math.random() * (window.innerHeight - btn.offsetHeight);
      btn.style.position = 'fixed';
      btn.style.left = x + 'px
