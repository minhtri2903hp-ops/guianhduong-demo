<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cho mình hỏi xíu nha</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      background-color: #f0fbfb;
      font-family: 'Arial', sans-serif;
      flex-direction: column;
      text-align: center;
      padding: 20px;
      overflow-x: hidden;
    }

    .container {
      max-width: 600px;
      width: 100%;
    }

    h1 {
      font-size: 2.2em;
      color: #0d7a73;
      margin-bottom: 20px;
      line-height: 1.35;
    }

    .buttons {
      margin-top: 20px;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 16px;
      flex-wrap: wrap;
    }

    .yes-button {
      font-size: 1.5em;
      padding: 12px 26px;
      background-color: #39c5bb;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      transition: all 0.15s ease;
      box-shadow: 0 4px 12px rgba(57, 197, 187, 0.3);
    }

    .yes-button:hover {
      background-color: #2aa89f;
    }

    .no-button {
      font-size: 1.5em;
      padding: 12px 26px;
      background-color: #ff6b81;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0 4px 12px rgba(255, 107, 129, 0.2);
    }

    .gif_container img {
      max-width: 260px;
      width: 100%;
      height: auto;
      border-radius: 16px;
      margin-top: 24px;
      box-shadow: 0 8px 24px rgba(57, 197, 187, 0.15);
    }

    #yesPage {
      display: none;
    }

    .header_text {
      font-size: 2.6em;
      color: #0d7a73;
    }
  </style>
</head>
<body>

  <!-- Màn hình 1: Hỏi -->
  <div class="container" id="askPage">
    <h1>Làm người yêu mình nhé?</h1>
    <div class="buttons">
      <button class="yes-button" onclick="handleYesClick()">Đồng ý</button>
      <button class="no-button" onclick="handleNoClick()">Không nha</button>
    </div>
    <div class="gif_container">
      <img
        src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/8c3c3cbd-7a4c-43da-b1cb-0a207be30230/dixdo22-7f42f7c1-1344-4843-8334-4cbbb22cd9bb.gif?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi84YzNjM2NiZC03YTRjLTQzZGEtYjFjYi0wYTIwN2JlMzAyMzAvZGl4ZG8yMi03ZjQyZjdjMS0xMzQ0LTQ4NDMtODMzNC00Y2JiYjIyY2Q5YmIuZ2lmIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.XjOv2uL_Lllb4IACFJE0-TG6ij6mhCeK99mwXcmcC88"
        alt="Hatsune Miku"
      />
    </div>
  </div>

  <!-- Màn hình 2: Khi bấm Đồng ý -->
  <div class="container" id="yesPage">
    <h1 class="header_text">Biết ngay là sẽ đồng ý mà! 💙</h1>
    <div class="gif_container">
      <img
        src="https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/8c3c3cbd-7a4c-43da-b1cb-0a207be30230/dixdo22-7f42f7c1-1344-4843-8334-4cbbb22cd9bb.gif?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi84YzNjM2NiZC03YTRjLTQzZGEtYjFjYi0wYTIwN2JlMzAyMzAvZGl4ZG8yMi03ZjQyZjdjMS0xMzQ0LTQ4NDMtODMzNC00Y2JiYjIyY2Q5YmIuZ2lmIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.XjOv2uL_Lllb4IACFJE0-TG6ij6mhCeK99mwXcmcC88"
        alt="Hatsune Miku Happy"
      />
    </div>
  </div>

  <script>
    const messages = [
      "Thật hả?",
      "Chắc chưa đó??",
      "Suy nghĩ kỹ lại đi mà...",
      "Năn nỉ luôn á...",
      "Nghĩ lại chút xíu thôi!",
      "Từ chối là mình buồn lắm đó...",
      "Buồn thật sự luôn á...",
      "Siêu cấp buồn luôn rồi...",
      "Thôi được rồi, không hỏi nữa...",
      "Đùa thôi, bấm Đồng ý đi mà! 💙"
    ];

    let messageIndex = 0;

    function handleNoClick() {
      const noButton = document.querySelector(".no-button");
      const yesButton = document.querySelector(".yes-button");

      noButton.textContent = messages[messageIndex];
      messageIndex = (messageIndex + 1) % messages.length;

      const currentSize = parseFloat(
        window.getComputedStyle(yesButton).fontSize
      );
      yesButton.style.fontSize = `${currentSize * 1.5}px`;
    }

    function handleYesClick() {
      document.getElementById("askPage").style.display = "none";
      document.getElementById("yesPage").style.display = "block";
    }
  </script>
</body>
</html>
