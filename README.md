<!DOCTYPE html>
<html>
<head>
  <title>Digital Clock</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #111;
      font-family: Arial, sans-serif;
    }

    .clock {
      color: white;
      font-size: 60px;
      background: #222;
      padding: 30px 50px;
      border-radius: 15px;
      box-shadow: 0 0 20px rgba(255,255,255,0.1);
    }
  </style>
</head>
<body>

  <div class="clock" id="clock">00:00:00</div>

  <script>
    function updateClock() {
      let now = new Date();
      let time = now.toLocaleTimeString();
      document.getElementById("clock").innerHTML = time;
    }

    setInterval(updateClock, 1000);
    updateClock();
  </script>

</body>
</html>
