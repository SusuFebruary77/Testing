<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <title>Untuk Kamu</title>
  <style>
    body {
      background: linear-gradient(135deg, #fbc2eb, #a6c1ee);
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .card {
      background: white;
      padding: 25px 30px;
      border-radius: 15px;
      text-align: center;
      max-width: 400px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.15);
    }
    h1 {
      color: #444;
    }
    p {
      color: #666;
      line-height: 1.6;
    }
    button {
      margin-top: 15px;
      padding: 10px 18px;
      border: none;
      border-radius: 20px;
      background: #6a89cc;
      color: white;
      font-size: 14px;
      cursor: pointer;
    }
    button:hover {
      background: #4a69bd;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>Hai 👋</h1>
    <p id="text">
      Terima kasih sebab pernah jadi sebahagian daripada cerita hidup aku.
    </p>
    <button onclick="changeText()">Klik sini</button>
  </div>

  <script>
    function changeText() {
      document.getElementById("text").innerText =
        "Walaupun kisah kita tak sampai ke akhir yang sama, aku doakan yang terbaik untuk masa depan kau. Jaga diri ✨";
    }
  </script>
</body>
</html>
