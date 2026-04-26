<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Real-Time Search App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .container {
      background: #fff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      width: 400px;
    }
    h2 {
      text-align: center;
      margin-bottom: 20px;
    }
    input {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
      margin-bottom: 20px;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    li {
      padding: 10px;
      border-bottom: 1px solid #eee;
    }
    li.hidden {
      display: none;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Real-Time Search</h2>
    <input type="text" id="searchInput" placeholder="Type to search...">
    <ul id="itemList">
      <li>Apple</li>
      <li>Banana</li>
      <li>Orange</li>
      <li>Mango</li>
      <li>Pineapple</li>
      <li>Strawberry</li>
      <li>Watermelon</li>
    </ul>
  </div>

  <script>
    const searchInput = document.getElementById("searchInput");
    const items = document.querySelectorAll("#itemList li");

    searchInput.addEventListener("input", () => {
      const query = searchInput.value.toLowerCase();
      items.forEach(item => {
        item.classList.toggle("hidden", !item.textContent.toLowerCase().includes(query));
      });
    });
  </script>
</body>
</html>
