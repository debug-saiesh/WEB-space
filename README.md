
# WEB-spa[index.html](https://github.com/user-attachments/files/37081020/index.html)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Website</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
body {
    font-family: Arial, sans-serif;
    background: #0f172a;
    color: white;
}
nav {
    background: #1e293b;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}
nav h2 { color: #38bdf8; }
nav a {
    color: white;
    text-decoration: none;
    margin-left: 15px;
}
nav a:hover { color: #38bdf8; }
.hero {
    background: linear-gradient(135deg,#0f172a,#1e40af);
    text-align: center;
    padding: 100px 20px;
}
.hero h1 {
    font-size: 42px;
    margin-bottom: 15px;
}
.hero p {
    color: #cbd5e1;
    margin-bottom: 30px;
}
.btn {
    background: #38bdf8;
    color: #0f172a;
    padding: 12px 25px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: bold;
}
.btn:hover { background: white; }
section {
    padding: 45px 8%;
    text-align: center;
}
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    margin-top: 25px;
}
.card {
    flex: 1 1 200px;
    background: #1e293b;
    padding: 30px 20px;
    border-radius: 12px;
    transition: 0.3s;
}
.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 5px 20px #38bdf840;
}
.card h3 {
    color: #38bdf8;
    margin-bottom: 15px;
}
footer {
    background: #1e293b;
    text-align: center;
    padding: 20px;
    color: #94a3b8;
}
</style>
</head>
<body>
<nav>
    <h2>WebSpace</h2>
    <div><a href="#home">Home</a><a href="#about">About</a></div>
</nav>
<header class="hero" id="home">
    <h1>Welcome to WebSpace</h1>
    <p>A modern website hosted using GitHub Pages.</p>
    <a class="btn" href="#about">Explore More</a>
</header>
<section id="about">
    <h2>Website Features</h2>
    <div class="cards">
        <div class="card"><h3>HTML5</h3><p>Creates the website structure.</p></div>
        <div class="card"><h3>CSS3</h3><p>Provides attractive visual styling.</p></div>
        <div class="card"><h3>GitHub Pages</h3><p>Publishes websites for free.</p></div>
    </div>
</section>
<footer>© 2027 WebSpace | Hosted on GitHub Pages</footer>
</body>
</html>
