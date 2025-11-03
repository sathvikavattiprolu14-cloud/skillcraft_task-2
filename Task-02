<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Number Guessing Game</title>

  <style>
    :root {
      --bg: #0f1724;
      --card: #111827;
      --accent: #06b6d4;
      --muted: #9ca3af;
      --success: #10b981;
      --danger: #ef4444;
      --glass: rgba(255, 255, 255, 0.04);
      --radius: 14px;
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }

    * {
      box-sizing: border-box;
    }

    html, body {
      height: 100%;
    }

    body {
      margin: 0;
      background: linear-gradient(180deg, #08101a 0%, #0b1220 100%);
      color: #e6eef6;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
    }

    .card {
      width: 100%;
      max-width: 920px;
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.02), rgba(255, 255, 255, 0.01));
      border-radius: var(--radius);
      padding: 32px;
      box-shadow: 0 0 40px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    h1 {
      color: var(--accent);
    }

    input, button {
      padding: 12px 16px;
      border-radius: var(--radius);
      border: none;
      margin: 8px;
      font-size: 16px;
    }

    input {
      width: 120px;
      text-align: center;
      background: var(--card);
      color: #fff;
    }

    button {
      background: var(--accent);
      color: #fff;
      cursor: pointer;
    }

    button:hover {
      background: var(--success);
    }

    .message {
      margin-top: 16px;
      font-size: 18px;
    }
  </style>
</head>

<body>
  <div class="card">
    <h1>Number Guessing Game</h1>
    <p>Guess a number between 1 and 100</p>
    <input type="number" id="guessInput" placeholder="Enter guess" />
    <button onclick="checkGuess()">Guess</button>
    <div class="message" id="message"></div>
  </div>

  <script>
    const randomNumber = Math.floor(Math.random() * 100) + 1;

    function checkGuess() {
      const guess = Number(document.getElementById("guessInput").value);
      const message = document.getElementById("message");

      if (!guess || guess < 1 || guess > 100) {
        message.textContent = "Please enter a number between 1 and 100!";
        message.style.color = "var(--danger)";
        return;
      }

      if (guess === randomNumber) {
        message.textContent = "🎉 Correct! You guessed the number!";
        message.style.color = "var(--success)";
      } else if (guess > randomNumber) {
        message.textContent = "Too high! Try again.";
        message.style.color = "var(--accent)";
      } else {
        message.textContent = "Too low! Try again.";
        message.style.color = "var(--accent)";
      }
    }
  </script>
</body>
</html>
