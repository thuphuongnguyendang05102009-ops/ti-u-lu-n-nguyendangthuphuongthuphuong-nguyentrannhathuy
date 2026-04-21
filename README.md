<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Menu Quán Ăn Thượng Hàng Phương Huy </title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
            background: #f5f5f5;
        }

        header {
            background: #ff5722;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background: #333;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }

        nav a:hover {
            color: yellow;
        }

        .container {
            padding: 20px;
        }

        .menu {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
        }

        .item {
            background: white;
            width: 220px;
            margin: 10px;
            padding: 10px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 0 5px gray;
        }

        .item img {
            width: 100%;
            height: 140px;
            object-fit: cover;
            border-radius: 10px;
        }

        .price {
            color: red;
            font-weight: bold;
        }

        footer {
            background: #222;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

<header>
    <h1>🍜 Quán Ăn Ngon</h1>
</header>

<nav>
    <a href="#">Trang chủ</a>
    <a href="#">Menu</a>
    <a href="#">Liên hệ</a>
</nav>

<div class="container">
    <h2>Menu món ăn</h2>

    <div class="menu">

        <div class="item">
            <img src="hinhanh/tải xuống (1).jfif">
    
            <h3>Heo rừng sa tế </h3>
            <p class="price">100.000đ</p>
        </div>

        <div class="item">
            <img src="hinhanh/lau-thai-lan.jpg">
            <h3>Lẩu Thái Lan</h3>
            <p class="price">150.000đ</p>
        </div>

        <div class="item">
            <img src="hinhanh/hq720.jpg">
            <h3>Bún bò huế</h3>
            <p class="price">70.000đ</p>
        </div>

        <div class="item">
            <img src="hinhanh/365419-top-of-the-town-tang-25-windsor-set-bo-wagyu-thuong-hang.jpg">
            <h3>bò nướng  đá wagyu</h3>
            <p class="price">250.000đ</p>
        </div>

    </div>
</div>

<footer>
    © 2026 - Website menu quán ăn
</footer>

</body>
</html>
