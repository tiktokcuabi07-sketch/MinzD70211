# MinzD70211
<!DOCTYPE html><html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gửi đến người tôi thích ❤️</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Segoe UI', sans-serif;
    }
    .card {
      background: white;
      padding: 30px 40px;
      border-radius: 16px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 420px;
      animation: fadeIn 1.5s ease;
    }
    h1 {
      color: #e11d48;
      margin-bottom: 10px;
    }
    p {
      color: #374151;
      font-size: 16px;
      line-height: 1.6;
    }
    .buttons {
      margin-top: 20px;
    }
    button {
      padding: 10px 18px;
      font-size: 15px;
      border: none;
      border-radius: 20px;
      cursor: pointer;
      margin: 0 10px;
      transition: 0.3s;
    }
    #yes {
      background: #22c55e;
      color: white;
    }
    #no {
      background: #ef4444;
      color: white;
      position: relative;
    }
    button:hover {
      transform: scale(1.05);
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .heart {
      position: fixed;
      bottom: -20px;
      font-size: 20px;
      animation: floatUp 4s linear forwards;
    }
    @keyframes floatUp {
      to {
        transform: translateY(-110vh);
        opacity: 0;
      }
    }
  </style>
</head>
<body>
  <div class="card">
  
    <h1>💖 Gửi Thư 💖</h1>
    <p>
      Tớ không giỏi nói lời hoa mỹ…<br>
      Nhưng mỗi lần nhìn thấy cậu,<br>
      tim tớ lại lỡ nhịp một chút 🥺<br><br>
      Cậu có đồng ý làm người yêu tớ không?
    </p>
    <div class="buttons">
      <button id="yes" onclick="yesClick()">Đồng ý 💕</button>
      <button id="Yes:)" onmouseover="moveNo()``YesThư
