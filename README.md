
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Colectivos de Buenos Aires</title>

<style>
body {
    margin: 0;
    padding: 20px;
    background: #0057B8;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
}

h1 {
    margin-bottom: 25px;
}

.galeria {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    max-width: 1000px;
    margin: auto;
}

.galeria img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border: 3px solid white;
    border-radius: 12px;
}

@media(max-width: 600px) {
    .galeria {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<h1>🚌 COLECTIVOS DE BUENOS AIRES 🇦🇷</h1>
<p>Galería de colectivos argentinos</p>

<div class="galeria">

<img src="https://images.unsplash.com/photo-1570125909232-eb263c188f7e" alt="Colectivo 1">

<img src="https://images.unsplash.com/photo-1544620347-c4fd4a3d5957" alt="Colectivo 2">

<img src="https://images.unsplash.com/photo-1572862905000-c5b7c4f6c9c5" alt="Colectivo 3">

<img src="https://images.unsplash.com/photo-1570125909517-53cb21c89ff2" alt="Colectivo 4">

<img src="https://images.unsplash.com/photo-1577083552431-6e5fd01aa342" alt="Colectivo 5">

<img src="https://images.unsplash.com/photo-1549317661-bd32c8ce0db2" alt="Colectivo 6">

</div>

</body>
</html>

