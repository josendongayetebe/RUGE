print(r"""<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="RUGE-EG, Repositorio Académico Nacional de Guinea Ecuatorial.">
<title>RUGE-EG | Repositorio Académico Nacional</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --green: #0f2e1f;
  --green2: #19452f;
  --gold: #c8a96a;
  --cream: #fdfbf5;
  --white: #ffffff;
  --paper: #fffdf7;
  --text: #24352c;
  --muted: #778178;
  --line: #e8e0d0;
  --shadow: 0 12px 35px rgba(15,46,31,.08);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background: var(--cream);
  color: var(--text);
  line-height: 1.6;
}

button, input, select, textarea {
  font: inherit;
}

button { cursor: pointer; }

a {
  text-decoration: none;
  color: inherit;
}

/* HEADER */

header {
  background: var(--green);
  color: white;
  position: sticky;
  top: 0;
  z-index: 100;
  border-bottom: 2px solid var(--gold);
}

.navbar {
  max-width: 1250px;
  margin: auto;
  padding: 16px 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  width: 46px;
  height: 46px;
  border: 1px solid var(--gold);
  display: grid;
  place-items: center;
  color: var(--gold);
  font-family: Georgia, serif;
  font-size: 22px;
}

.logo h2 {
  font-family: 'Playfair Display', serif;
  font-size: 24px;
  letter-spacing: 2px;
}

.logo small {
  display: block;
  color: #d8c9a5;
  font-size: 9px;
  letter-spacing: 1.5px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 27px;
}

.nav-links a {
  font-size: 13px;
  color: #eee;
  transition: .3s;
}

.nav-links a:hover {
  color: var(--gold);
}

.btn {
  border: none;
  padding: 12px 20px;
  border-radius: 4px;
  font-weight: 700;
  font-size: 13px;
  transition: .3s;
}

.btn-gold {
  background: var(--gold);
  color: var(--green);
}

.btn-gold:hover {
  background: #dfc48d;
  transform: translateY(-2px);
}

.btn-outline {
  border: 1px solid var(--gold);
  background: transparent;
  color: white;
}

/* HERO */

.hero {
  background:
    linear-gradient(90deg, rgba(10,37,24,.97), rgba(10,37,24,.83)),
    url('https://images.unsplash.com/photo-1507842217343-583bb7270b66?auto=format&fit=crop&w=1800&q=85');
  background-size: cover;
  background-position: center;
  color: white;
  padding: 105px 25px 100px;
}

.hero-content {
  max-width: 1150px;
  margin: auto;
}

.eyebrow {
  color: var(--gold);
  letter-spacing: 3px;
  font-size: 11px;
  font-weight: 700;
  margin-bottom: 22px;
}

.hero h1 {
  font-family: 'Playfair Display', serif;
  font-size: clamp(38px, 6vw, 65px);
  line-height: 1.13;
  max-width: 750px;
  margin-bottom: 22px;
}

.hero h1 span {
  color: var(--gold);
}

.hero p {
  max-width: 650px;
  color: #d9e1db;
  font-size: 15px;
  margin-bottom: 35px;
}

.hero-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

/* SEARCH */

.search-area {
  max-width: 1000px;
  margin: -35px auto 0;
  padding: 0 20px;
  position: relative;
}

.search-box {
  background: white;
  box-shadow: var(--shadow);
  padding: 15px;
  display: flex;
  gap: 12px;
  border: 1px solid var(--line);
}

.search-box input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  padding: 12px;
  font-size: 14px;
}

/* GENERAL */

.container {
  max-width: 1150px;
  margin: auto;
  padding: 75px 25px;
}

.section-heading {
  margin-bottom: 35px;
}

.section-heading small {
  color: #a38449;
  font-weight: 700;
  letter-spacing: 2px;
  font-size: 10px;
}

.section-heading h2 {
  font-family: 'Playfair Display', serif;
  font-size: 35px;
  color: var(--green);
  margin-top: 8px;
}

.section-heading p {
  color: var(--muted);
  font-size: 13px;
  margin-top: 8px;
}

/* STATISTICS */

.stats {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 18px;
  margin-top: 65px;
}

.stat-card {
  background: white;
  padding: 25px;
  border: 1px solid var(--line);
  border-bottom: 3px solid var(--gold);
}

.stat-card strong {
  font-family: 'Playfair Display', serif;
  font-size: 32px;
  color: var(--green);
  display: block;
}

.stat-card span {
  color: var(--muted);
  font-size: 12px;
}

/* CATEGORIES */

.categories {
  display: grid;
  grid-template-columns: repeat(4,1fr);
  gap: 17px;
}

.category {
  padding: 25px 20px;
  background: white;
  border: 1px solid var(--line);
  transition: .3s;
}

.category:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow);
  border-color: var(--gold);
}

.category .symbol {
  font-size: 27px;
  margin-bottom: 12px;
}

.category h3 {
  font-size: 14px;
  color: var(--green);
}

.category p {
  color: var(--muted);
  font-size: 11px;
  margin-top: 6px;
}

/* CATALOG */

.catalog {
  background: #f5f2e9;
}

.filters {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 25px;
}

.filters select {
  background: white;
  border: 1px solid var(--line);
  padding: 12px;
  color: var(--text);
  outline: none;
  border-radius: 3px;
}

.document-grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 20px;
}

.document {
  background: white;
  border: 1px solid var(--line);
  padding: 24px;
  transition: .3s;
}

.document:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow);
}

.doc-type {
  display: inline-block;
  background: #edf3ed;
  color: var(--green);
  padding: 6px 10px;
  font-size: 10px;
  font-weight: 700;
  margin-bottom: 15px;
}

.document h3 {
  font-family: 'Playfair Display', serif;
  font-size: 18px;
  line-height: 1.4;
  margin-bottom: 12px;
  color: var(--green);
}

.document p {
  font-size: 12px;
  color: var(--muted);
  margin-bottom: 8px;
}

.document button {
  margin-top: 15px;
  color: #97743b;
  border: none;
  background: none;
  font-weight: 700;
  font-size: 12px;
}

.empty {
  grid-column: 1/-1;
  padding: 40px;
  text-align: center;
  background: white;
  color: var(--muted);
}

/* UPLOAD */

.upload-section {
  background: var(--green);
  color: white;
}

.upload-section .section-heading h2 {
  color: white;
}

.upload-section .section-heading p {
  color: #c5d0c8;
}

.upload-form {
  max-width: 750px;
  background: white;
  color: var(--text);
  padding: 30px;
  border-radius: 4px;
  box-shadow: var(--shadow);
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 17px;
}

.form-group {
  margin-bottom: 17px;
}

.form-group.full {
  grid-column: 1/-1;
}

.form-group label {
  display: block;
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 7px;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--line);
  border-radius: 3px;
  outline: none;
  background: #fffefa;
}

.form-group textarea {
  min-height: 100px;
  resize: vertical;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  border-color: var(--gold);
}

/* FOOTER */

footer {
  background: #092216;
  color: white;
  padding: 45px 25px;
}

.footer-content {
  max-width: 1150px;
  margin: auto;
  display: flex;
  justify-content: space-between;
  gap: 30px;
  flex-wrap: wrap;
}

.footer-content p {
  color: #b9c7bd;
  font-size: 12px;
  margin-top: 10px;
}

.footer-bottom {
  max-width: 1150px;
  margin: 30px auto 0;
  padding-top: 20px;
  border-top: 1px solid #31503d;
  color: #aab8ae;
  font-size: 11px;
}

/* RESPONSIVE */

@media(max-width:850px) {
  .nav-links {
    gap: 12px;
  }

  .categories {
    grid-template-columns: repeat(2,1fr);
  }

  .document-grid {
    grid-template-columns: repeat(2,1fr);
  }

  .stats {
    grid-template-columns: repeat(2,1fr);
  }
}

@media(max-width:600px) {
  .navbar {
    flex-wrap: wrap;
    gap: 15px;
  }

  .nav-links {
    width: 100%;
    justify-content: space-between;
    gap: 8px;
  }

  .nav-links a {
    font-size: 11px;
  }

  .nav-links .btn {
    padding: 9px;
  }

  .hero {
    padding: 75px 20px;
  }

  .hero h1 {
    font-size: 39px;
  }

  .search-box {
    flex-direction: column;
  }

  .document-grid {
    grid-template-columns: 1fr;
  }

  .form-grid {
    grid-template-columns: 1fr;
  }

  .form-group.full {
    grid-column: auto;
  }

  .container {
    padding: 55px 20px;
  }

  .section-heading h2 {
    font-size: 29px;
  }
}
</style>
</head>

<body>

<header>
  <nav class="navbar">
    <a href="#inicio" class="logo">
      <div class="logo-icon">R</div>
      <div>
        <h2>RUGE-EG</h2>
        <small>REPOSITORIO ACADÉMICO NACIONAL</small>
      </div>
    </a>

    <div class="nav-links">
      <a href="#inicio">Inicio</a>
      <a href="#categorias">Áreas</a>
      <a href="#documentos">Documentos</a>
      <a href="#publicar">Publicar</a>
      <button class="btn btn-gold" onclick="alert('El módulo de usuarios estará disponible con el backend.')">
        Acceder
      </button>
    </div>
  </nav>
</header>

<main>

<section class="hero" id="inicio">
  <div class="hero-content">
    <div class="eyebrow">CONOCIMIENTO · INVESTIGACIÓN · FUTURO</div>

    <h1>
      El conocimiento de Guinea Ecuatorial,
      <span>al alcance de todos.</span>
    </h1>

    <p>
      Una biblioteca digital centralizada para preservar, consultar,
      compartir y difundir las investigaciones científicas y académicas
      producidas en Guinea Ecuatorial.
    </p>

    <div class="hero-actions">
      <a href="#documentos" class="btn btn-gold">Explorar investigaciones</a>
      <a href="#publicar" class="btn btn-outline">Publicar un trabajo</a>
    </div>
  </div>
</section>

<div class="search-area">
  <div class="search-box">
    <input
      type="search"
      id="searchInput"
      placeholder="Buscar tesis, investigaciones, autores o universidades..."
    >
    <button class="btn btn-gold" onclick="renderDocuments()">Buscar</button>
  </div>
</div>

<section class="container">
  <div class="section-heading">
    <small>RUGE EN CIFRAS</small>
    <h2>Un espacio para el conocimiento</h2>
    <p>El crecimiento de la producción académica nacional.</p>
  </div>

  <div class="stats">
    <div class="stat-card">
      <strong id="totalDocs">3</strong>
      <span>Investigaciones registradas</span>
    </div>
    <div class="stat-card">
      <strong>4+</strong>
      <span>Áreas de conocimiento</span>
    </div>
    <div class="stat-card">
      <strong>01</strong>
      <span>Repositorio nacional</span>
    </div>
    <div class="stat-card">
      <strong>100%</strong>
      <span>Enfoque académico</span>
    </div>
  </div>
</section>

<section class="container" id="categorias">
  <div class="section-heading">
    <small>ÁREAS DE CONOCIMIENTO</small>
    <h2>Explora por disciplinas</h2>
    <p>Encuentra investigaciones según tu campo de estudio.</p>
  </div>

  <div class="categories">
    <div class="category">
      <div class="symbol">⚖️</div>
      <h3>Derecho</h3>
      <p>Legislación, jurisprudencia y ciencias jurídicas.</p>
    </div>

    <div class="category">
      <div class="symbol">🌍</div>
      <h3>Relaciones Internacionales</h3>
      <p>Diplomacia, política exterior y cooperación.</p>
    </div>

    <div class="category">
      <div class="symbol">📊</div>
      <h3>Economía</h3>
      <p>Desarrollo económico y administración.</p>
    </div>

    <div class="category">
      <div class="symbol">💻</div>
      <h3>Tecnología</h3>
      <p>Informática, innovación y transformación digital.</p>
    </div>
  </div>
</section>

<section class="catalog" id="documentos">
  <div class="container">
    <div class="section-heading">
      <small>BIBLIOTECA DIGITAL</small>
      <h2>Investigaciones académicas</h2>
      <p>Consulta los documentos disponibles en el repositorio.</p>
    </div>

    <div class="filters">
      <select id="typeFilter" onchange="renderDocuments()">
        <option value="">Todos los documentos</option>
        <option value="TFG">Trabajo de Fin de Grado</option>
        <option value="Tesis">Tesis</option>
        <option value="Monografía">Monografía</option>
        <option value="Artículo">Artículo científico</option>
      </select>

      <select id="areaFilter" onchange="renderDocuments()">
        <option value="">Todas las áreas</option>
        <option value="Derecho">Derecho</option>
        <option value="Relaciones Internacionales">Relaciones Internacionales</option>
        <option value="Economía">Economía</option>
        <option value="Tecnología">Tecnología</option>
      </select>
    </div>

    <div class="document-grid" id="documentGrid"></div>
  </div>
</section>

<section class="upload-section" id="publicar">
  <div class="container">
    <div class="section-heading">
      <small>CONTRIBUYE AL CONOCIMIENTO</small>
      <h2>Comparte tu investigación</h2>
      <p>
        Incorpora tu producción académica al catálogo de RUGE-EG.
      </p>
    </div>

    <form class="upload-form" id="uploadForm">
      <div class="form-grid">

        <div class="form-group full">
          <label>Título de la investigación</label>
          <input type="text" id="title" required placeholder="Introduce el título">
        </div>

        <div class="form-group">
          <label>Nombre del autor</label>
          <input type="text" id="author" required placeholder="Nombre completo">
        </div>

        <div class="form-group">
          <label>Universidad</label>
          <input type="text" id="university" required placeholder="Nombre de la universidad">
        </div>

        <div class="form-group">
          <label>Tipo de documento</label>
          <select id="docType" required>
            <option value="">Seleccionar</option>
            <option>TFG</option>
            <option>Tesis</option>
            <option>Monografía</option>
            <option>Artículo</option>
          </select>
        </div>

        <div class="form-group">
          <label>Área de conocimiento</label>
          <select id="area" required>
            <option value="">Seleccionar</option>
            <option>Derecho</option>
            <option>Relaciones Internacionales</option>
            <option>Economía</option>
            <option>Tecnología</option>
          </select>
        </div>

        <div class="form-group full">
          <label>Resumen de la investigación</label>
          <textarea id="description" required placeholder="Describe brevemente tu trabajo..."></textarea>
        </div>

        <div class="form-group full">
          <label>Archivo PDF</label>
          <input type="file" id="pdfFile" accept=".pdf" required>
        </div>

      </div>

      <button class="btn btn-gold" type="submit">
        Registrar investigación
      </button>

      <p style="font-size:11px;color:#778178;margin-top:15px">
        Demostración: los datos se guardan localmente en este navegador.
        La publicación definitiva requiere revisión y un servidor.
      </p>
    </form>
  </div>
</section>

</main>

<footer>
  <div class="footer-content">
    <div>
      <div class="logo">
        <div class="logo-icon">R</div>
        <div>
          <h2>RUGE-EG</h2>
          <small>CONOCIMIENTO SIN FRONTERAS</small>
        </div>
      </div>
      <p>Repositorio Académico Nacional de Guinea Ecuatorial.</p>
    </div>

    <div>
      <h4>Plataforma</h4>
      <p><a href="#inicio">Inicio</a></p>
      <p><a href="#documentos">Biblioteca digital</a></p>
      <p><a href="#publicar">Publicar investigación</a></p>
    </div>
  </div>

  <div class="footer-bottom">
    © 2026 RUGE-EG. Todos los derechos reservados.
    Plataforma de difusión del conocimiento académico.
  </div>
</footer>

<script>

// DOCUMENTOS DE EJEMPLO

const initialDocuments = [
  {
    title: "La cooperación internacional en África Central",
    author: "Investigador académico",
    university: "UNGE",
    type: "TFG",
    area: "Relaciones Internacionales",
    description: "Análisis de los mecanismos de cooperación internacional."
  },
  {
    title: "El sistema jurídico de Guinea Ecuatorial",
    author: "Investigador académico",
    university: "UNGE",
    type: "Monografía",
    area: "Derecho",
    description: "Estudio del ordenamiento jurídico nacional."
  },
  {
    title: "Desarrollo económico y transformación digital",
    author: "Investigador académico",
    university: "UNGE",
    type: "Tesis",
    area: "Economía",
    description: "Análisis de la economía y la innovación tecnológica."
  }
];

function getDocuments() {
  return JSON.parse(localStorage.getItem("ruge-docs"))
    || initialDocuments;
}

function saveDocuments(docs) {
  localStorage.setItem("ruge-docs", JSON.stringify(docs));
}

function renderDocuments() {
  const docs = getDocuments();

  const search = document.getElementById("searchInput")
    .value.toLowerCase();

  const type = document.getElementById("typeFilter").value;
  const area = document.getElementById("areaFilter").value;

  const filtered = docs.filter(doc => {
    const matchesSearch =
      (doc.title + " " + doc.author + " " + doc.university)
      .toLowerCase().includes(search);

    return matchesSearch &&
      (!type || doc.type === type) &&
      (!area || doc.area === area);
  });

  const grid = document.getElementById("documentGrid");

  grid.innerHTML = "";

  document.getElementById("totalDocs").textContent = docs.length;

  if (!filtered.length) {
    grid.innerHTML =
      '<div class="empty">No se encontraron investigaciones.</div>';
    return;
  }

  filtered.forEach(doc => {
    const card = document.createElement("article");
    card.className = "document";

    const badge = document.createElement("span");
    badge.className = "doc-type";
    badge.textContent = doc.type;

    const heading = document.createElement("h3");
    heading.textContent = doc.title;

    const author = document.createElement("p");
    author.textContent = "Autor: " + doc.author;

    const university = document.createElement("p");
    university.textContent = "Universidad: " + doc.university;

    const category = document.createElement("p");
    category.textContent = "Área: " + doc.area;

    const description = document.createElement("p");
    description.textContent = doc.description;

    card.append(badge, heading, author, university, category, description);

    if (doc.fileData) {
      const link = document.createElement("a");
      link.href = doc.fileData;
      link.download = doc.fileName || "investigacion.pdf";
      link.textContent = "Consultar PDF ↓";
      link.style.cssText =
        "display:inline-block;margin-top:15px;color:#97743b;font-size:12px;font-weight:bold";
      card.appendChild(link);
    }

    grid.appendChild(card);
  });
}

// BUSCADOR

document.getElementById("searchInput")
  .addEventListener("input", renderDocuments);

// PUBLICAR DOCUMENTOS

document.getElementById("uploadForm")
  .addEventListener("submit", function(event) {

    event.preventDefault();

    const file = document.getElementById("pdfFile").files[0];

    if (!file || file.type !== "application/pdf") {
      alert("Debes seleccionar un archivo PDF válido.");
      return;
    }

    // Limitar el tamaño para esta demostración local
    if (file.size > 1500000) {
      alert("El PDF debe pesar menos de 1,5 MB en esta demostración.");
      return;
    }

    const reader = new FileReader();

    reader.onload = function() {

      const newDocument = {
        title: document.getElementById("title").value,
        author: document.getElementById("author").value,
        university: document.getElementById("university").value,
        type: document.getElementById("docType").value,
        area: document.getElementById("area").value,
        description: document.getElementById("description").value,
        fileName: file.name,
        fileData: reader.result
      };

      const docs = getDocuments();

      docs.unshift(newDocument);

      try {
        saveDocuments(docs);
      } catch (error) {
        alert("No hay espacio suficiente para guardar el PDF localmente.");
        return;
      }

      alert("Investigación registrada en esta demostración.");

      document.getElementById("uploadForm").reset();

      renderDocuments();

      document.getElementById("documentos")
        .scrollIntoView({behavior:"smooth"});
    };

    reader.readAsDataURL(file);
  });

// INICIAR PLATAFORMA

renderDocuments();

</script>

</body>
</html>
""")
