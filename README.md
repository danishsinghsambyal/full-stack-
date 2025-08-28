2.1
<!DOCTYPE html>
<html>
<head>
  <title>Live Character Counter</title>
</head>
<body>
  <h2>Live Character Counter</h2>

  <textarea id="myTextarea" rows="6" cols="40" placeholder="Type here..."></textarea>
  <p>Characters typed: <span id="count">0</span></p>

  <script>
    var textarea = document.getElementById("myTextarea");
    var count = document.getElementById("count");

    textarea.addEventListener("input", function() {
      count.textContent = textarea.value.length;
    });
  </script>
</body>
</html>

2.2
<!DOCTYPE html>
<html>
<head>
  <title>Dynamic Product Filter</title>
</head>
<body>
  <h2>Product List</h2>

  <label for="category">Filter by Category: </label>
  <select id="category">
    <option value="all">All</option>
    <option value="clothing">Clothing</option>
    <option value="electronics">Electronics</option>
    <option value="books">Books</option>
  </select>

  <ul id="products">
    <li data-category="clothing">T-Shirt</li>
    <li data-category="clothing">Jeans</li>
    <li data-category="electronics">Headphones</li>
    <li data-category="electronics">Smartphone</li>
    <li data-category="books">Novel</li>
    <li data-category="books">Cookbook</li>
  </ul>

  <script>
    var dropdown = document.getElementById("category");
    var items = document.querySelectorAll("#products li");

    dropdown.addEventListener("change", function() {
      var selected = dropdown.value;

      for (var i = 0; i < items.length; i++) {
        var category = items[i].getAttribute("data-category");

        if (selected === "all" || category === selected) {
          items[i].style.display = "list-item";
        } else {
          items[i].style.display = "none";
        }
      }
    });
  </script>
</body>
</html>

2.3
<!DOCTYPE html>
<html>
<head>
  <title>SVG Drawing Tool</title>
</head>
<body>
  <h2>SVG Drawing Tool</h2>

  <!-- SVG Canvas -->
  <svg id="drawingArea" width="600" height="400" style="border:1px solid black; background:#f9f9f9;">
  </svg>

  <script>
    var svg = document.getElementById("drawingArea");
    var drawing = false;
    var path;

    svg.addEventListener("mousedown", function(e) {
      drawing = true;
      // Start a new path
      path = document.createElementNS("http://www.w3.org/2000/svg", "path");
      path.setAttribute("stroke", "blue");
      path.setAttribute("fill", "none");
      path.setAttribute("stroke-width", 2);
      path.setAttribute("d", `M${e.offsetX},${e.offsetY}`);
      svg.appendChild(path);
    });

    svg.addEventListener("mousemove", function(e) {
      if (drawing) {
        var d = path.getAttribute("d");
        path.setAttribute("d", d + ` L${e.offsetX},${e.offsetY}`);
      }
    });

    svg.addEventListener("mouseup", function() {
      drawing = false;
    });

    svg.addEventListener("mouseleave", function() {
      drawing = false;
    });
  </script>
</body>
</html>
