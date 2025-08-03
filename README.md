# linh-tinh
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thế giới Truyện Tranh</title>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #fdf6f0;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #ff6f61;
      color: white;
      padding: 20px;
      text-align: center;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 30px;
    }
    .comic {
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      overflow: hidden;
      transition: transform 0.2s;
    }
    .comic:hover {
      transform: scale(1.03);
    }
    .comic img {
      width: 100%;
      height: auto;
    }
    .comic-info {
      padding: 15px;
    }
    .comic-info h3 {
      margin: 0 0 10px;
      color: #333;
    }
    .comic-info p {
      font-size: 14px;
      color: #666;
    }
    footer {
      text-align: center;
      padding: 20px;
      background-color: #ff6f61;
      color: white;
    }
  </style>
</head>
<body>
  <header>
    <h1>📖 Thế giới Truyện Tranh</h1>
    <p>Khám phá những bộ truyện hấp dẫn nhất!</p>
  </header>

  <div class="container">
    <div class="comic">
      <img src="https://upload.wikimedia.org/wikipedia/en/6/6f/One_Piece_1.png" alt="One Piece">
      <div class="comic-info">
        <h3>One Piece</h3>
        <p>Cuộc hành trình của Luffy và đồng đội để tìm kho báu huyền thoại.</p>
      </div>
    </div>

    <div class="comic">
      <img src="https://upload.wikimedia.org/wikipedia/en/2/2f/NarutoCoverTankobon1.jpg" alt="Naruto">
      <div class="comic-info">
        <h3>Naruto</h3>
        <p>Câu chuyện về cậu bé ninja Naruto và hành trình trở thành Hokage.</p>
      </div>
    </div>

    <div class="comic">
      <img src="https://upload.wikimedia.org/wikipedia/en/1/1e/Doraemon_volume_1_cover.jpg" alt="Doraemon">
      <div class="comic-info">
        <h3>Doraemon</h3>
        <p>Mèo máy Doraemon giúp Nobita vượt qua những rắc rối hàng ngày.</p>
      </div>
    </div>
  </div>

  <footer>
    &copy; 2025 Thế giới Truyện Tranh. Được tạo bởi Doan.
  </footer>
</body>
</html>
