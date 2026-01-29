Welcome to the Money-gram- wiki!
simple-website/
│
├── index.html
├── style.css
└── script.js<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<h1>Karibu kwenye Website yangu</h1>
<p>Hii ni project yangu ya kwanza GitHub.</p>

<button onclick="showMessage()">Bonyeza hapa</button>

<script src="script.js"></script>
</body>
</html>index.htmlbody {
    font-family: Arial;
    background-color: #f2f2f2;
    text-align: center;
    padding-top: 50px;
}

h1 {
    color: blue;
}

button {
    padding: 10px 20px;
    font-size: 16px;
}style.cssfunction showMessage() {
    alert("Asante kwa kutembelea website yangu!");
}script.js