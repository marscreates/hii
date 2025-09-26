<!DOCTYPE html>
<html>
<head>
  <title>Happy Birthday!</title>
  <style>
    body {
      background-color: #fff0f5;
      text-align: center;
      font-family: 'Comic Sans MS', cursive;
      padding-top: 100px;
    }
    h1 {
      font-size: 60px;
      color: #ff1493;
      animation: bounce 1s infinite;
      text-shadow: 0 0 10px #ff69b4, 0 0 20px #ff69b4;
    }
    p {
      font-size: 24px;
      color: #800080;
    }

    @keyframes bounce {
      0%, 100% { transform:translateY(0); }
      50% { transform: translateY(-20px); }
    }
  </style>

  <!-- 🎶 Background Music -->
  <audio autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-happyrock.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>

  <!-- 🎉 Confetti Script -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
  <script>
    window.onload = function() {
      alert("🎉 Surprise! Happy Birthday, Bestie! 🎂");
      confetti({
        particleCount: 200,
        spread: 70,
        origin: { y: 0.6 }
      });
    };
  </script>
</head>

<body>
  <h1>🎈 Happy Birthday, Bestie! 🎈</h1>
  <p>You're the sparkle in my code and the joy in my loop!<br>
     Wishing you a day full of love, laughter, and cake! 🍰</p>
</body>
</html>

