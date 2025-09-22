<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yummy Bites - Food Delivery</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      background-color: #fff8f0;
      color: #333;
    }

    header {
      background-color: #ff7043;
      color: white;
      padding: 2rem;
      text-align: center;
    }

    header h1 {
      margin-bottom: 0.5rem;
    }

    .hero {
      text-align: center;
      padding: 2rem;
    }

    .hero p {
      font-size: 1.1rem;
      margin-bottom: 1rem;
    }

    button {
      background-color: #ff7043;
      color: white;
      border: none;
      padding: 12px 25px;
      font-size: 16px;
      border-radius: 6px;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    button:hover {
      background-color: #e65100;
    }

    footer {
      text-align: center;
      padding: 1rem;
      margin-top: 2rem;
      color: #777;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <!-- Header Section -->
  <header>
    <h1>🍔 Yummy Bites</h1>
    <p>Delicious food delivered to your doorstep</p>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <p>Try our new range of spicy burgers and crispy fries! Freshly made, just for you.</p>
    <button onclick="orderNow()">Order Now</button>
  </section>

  <!-- Footer -->
  <footer>
    © 2025 Yummy Bites. All rights reserved.
  </footer>

  <!-- JavaScript -->
  <script>
    function orderNow() {
      alert("Thanks for clicking! Online ordering is coming soon 🍕");
    }
  </script>

</body>
</html>
