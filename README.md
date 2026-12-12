# HTML.Jesus
Maestra mi trabajo 

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Apple | Jesús Elias Vidal Fernández</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #f5f5f7;
    color: #1d1d1f;
}

header {
    background: #111;
    color: white;
    padding: 20px;
    text-align: center;
}

header h1 {
    font-size: 35px;
    letter-spacing: 3px;
}

nav {
    background: #222;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-size: 15px;
}

nav a:hover {
    color: #aaa;
}

.hero {
    background: linear-gradient(120deg, #111, #555);
    color: white;
    text-align: center;
    padding: 85px 20px;
}

.hero h2 {
    font-size: 45px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 19px;
}

.hero img {
    width: 230px;
    margin-top: 30px;
}

section {
    padding: 50px 8%;
    text-align: center;
}

section h2 {
    font-size: 32px;
    margin-bottom: 25px;
}

.productos {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
}

.producto {
    background: white;
    padding: 20px;
    border-radius: 18px;
    box-shadow: 0 4px 15px #0001;
    transition: 0.3s;
}

.producto:hover {
    transform: translateY(-7px);
}

.producto img {
    width: 100%;
    height: 190px;
    object-fit: contain;
}

.producto h3 {
    margin: 15px;
}

.producto p {
    color: #666;
    line-height: 1.5;
}

.historia {
    background: #e8e8ed;
    line-height: 1.8;
    font-size: 17px;
}

.galeria {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 15px;
}

.galeria img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 15px;
}

footer {
    background: #111;
    color: white;
    padding: 35px;
    text-align: center;
    line-height: 2;
}

footer h3 {
    color: #aaa;
}
</style>
</head>

<body>

<header>
    <h1>APPLE</h1>
    <p>Innovación, tecnología y diseño</p>
</header>

<nav>
    <a href="#inicio">Inicio</a>
    <a href="#productos">Productos</a>
    <a href="#historia">Historia</a>
    <a href="#galeria">Galería</a>
</nav>

<div class="hero" id="inicio">
    <h2>Think Different.</h2>
    <p>Descubre el mundo de Apple y su tecnología.</p>
    <img src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Apple_logo_black.svg"
         alt="Logo de Apple"
         style="background:white; border-radius:25px; padding:15px;">
</div>

<section id="productos">
    <h2>Productos Apple</h2>

    <div class="productos">

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1592899677977-9c10ca588bbd?w=600"
                 alt="iPhone">
            <h3>iPhone</h3>
            <p>Teléfonos inteligentes con tecnología avanzada.</p>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=600"
                 alt="MacBook">
            <h3>MacBook</h3>
            <p>Computadoras diseñadas para productividad y creatividad.</p>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=600"
                 alt="iPad">
            <h3>iPad</h3>
            <p>Tabletas versátiles para estudiar y trabajar.</p>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1546868871-7041f2a55e12?w=600"
                 alt="Apple Watch">
            <h3>Apple Watch</h3>
            <p>Relojes inteligentes para tu día a día.</p>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1600294037681-c80b4cb5b434?w=600"
                 alt="AirPods">
            <h3>AirPods</h3>
            <p>Audio inalámbrico y comodidad.</p>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=600"
                 alt="Tecnología y accesorios">
            <h3>Accesorios</h3>
            <p>Complementos para disfrutar del ecosistema Apple.</p>
        </div>

    </div>
</section>

<section class="historia" id="historia">
    <h2>Sobre Apple</h2>
    <p>
        Apple es una empresa tecnológica fundada en 1976 por
        Steve Jobs, Steve Wozniak y Ronald Wayne.
        Es reconocida mundialmente por desarrollar dispositivos
        electrónicos, programas y servicios innovadores.
        Entre sus productos más conocidos están el iPhone,
        Mac, iPad, Apple Watch y AirPods.
    </p>
</section>

<section id="galeria">
    <h2>Galería Apple</h2>

    <div class="galeria">
        <img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=600" alt="Teléfono">
        <img src="https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=600" alt="Laptop">
        <img src="https://images.unsplash.com/photo-1589739900243-4b52cd9dd8df?w=600" alt="Tablet">
        <img src="https://images.unsplash.com/photo-1508685096489-7aacd43bd3b1?w=600" alt="Reloj">
        <img src="https://images.unsplash.com/photo-1603351154351-5e2d0600bb77?w=600" alt="Auriculares">
        <img src="https://images.unsplash.com/photo-1498049794561-7780e7231661?w=600" alt="Tecnología">
    </div>
</section>

<footer>
    <h2>Proyecto de Desarrollo Web</h2>
    <h3>Estudiante</h3>
    <p>Jesús Elias Vidal Fernández</p>
    <p>Curso: 4c DAAI</p>
    <p>Marca seleccionada: Apple</p>
    <p>© 2026 - Proyecto educativo</p>
</footer>

</body>
</html>
