# modasermoqamimultimedia.io
/* Base Reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
}

html, body {
  height: 100%;
  margin: 0;
  display: flex;
  flex-direction: column;
}

.page-wrapper {
  flex: 1;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
}

.site-footer {
  background: #004c97;
  color: white;
  text-align: center;
  padding: 1rem 0;
}
/* Navbar */
.navbar {
  background-color: #004c97;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  position: relative;
}

.nav-brand {
  display: flex;
  align-items: center;         /* vertically center image and text */
  gap: 8px;                    /* space between image and text */
  font-size: 1.5rem;
  font-weight: bold;
  color: white;
}

.nav-toggle {
  font-size: 2rem;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  display: none;
}

.nav-menu {
  display: flex;
  list-style: none;
  gap: 1rem;
}

.nav-menu li a {
  color: white;
  text-decoration: none;
  padding: 0.5rem;
  transition: background 0.3s;
}

.nav-menu li a.active {
  background-color: white;
  color: #004c97;
  font-weight: bold;
  border-radius: 4px;
}

.nav-menu li a:hover {
  background: rgba(255, 255, 255, 0.2);
  border-radius: 4px;
}

/* Hero Section */
/* HERO SECTION */
/* Hero Section Setup */
.hero {
  position: relative;
  height: 60vh; /* Reduced from 100vh */
  min-height: 400px; /* Ensures it doesn't get too small on short screens */
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 20px;
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 0;
  background-color: rgba(0, 0, 0, 0.5); /* Dark overlay */
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 700px;
  color: white;
}

.hero h1 {
  font-size: 3.5rem;
  margin-bottom: 10px;
}

.hero p {
  font-size: 1.25rem;
  color: #f7f8f9;
  margin-bottom: 30px;
}


.hero::before {
  content: "";
  position: absolute;
  top: 0; left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5); /* adjust transparency */
  z-index: 1;
}

.hero-content {
  position: relative;
  z-index: 2; /* above overlay */
  max-width: 800px;
  margin: auto;
}

.cta {
  background: #f838cf;
  color: white;
  padding: 15px 30px;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
  font-size: 1.1rem;
  box-shadow: 0 8px 16px rgba(56, 189, 248, 0.3);
  transition: all 0.3s ease;
}

.cta:hover {
  background-color: #0ea5e9;   /* deeper blue */
  color: #e0f2fe;              /* lighter text */
  transform: scale(1.05);
  transition: all 0.3s ease;
}
/* Cards Layout */
.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding: 1rem;
  gap: 1.5rem;
}

.card {
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  width: 350px;
  overflow: hidden;
}

.card img {
  width: 100%;
}

.card-content {
  padding: 1rem;
  p{
    font-size: 1.6rem;
  }
  h3{
    font-size: 2rem;
  }
}

.site-footer {
  background: #004c97;
  color: white;
  text-align: center;
  padding: 1rem;
  margin-top: 2rem;
}

/* Responsive */
@media (max-width: 768px) {
  .nav-toggle {
    display: block;
  }

  .nav-menu {
    display: none;
    flex-direction: column;
    background: #004c97;
    position: absolute;
    top: 60px;
    right: 0;
    width: 100%;
    text-align: center;
    z-index: 10;
  }

  .nav-menu.open {
    display: flex;
  }

  .hero {
    height: 60vh;
    padding: 1rem;
  }

  .hero-content h1 {
    font-size: 1.8rem;
    padding: 2rem;
  }

  .cards {
    flex-direction: column;
    align-items: center;
  }
}


/* Card Hover Effect */
.card:hover {
  transform: scale(1.03);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}


/* Video Page */
.video-section {
  padding: 2rem;
  text-align: center;
}

/* Slideshow Gallery*/
.slideshow {
  padding: 2rem;
  text-align: center;
}

.slideshow-container {
  max-width: 100%;
  margin: auto;
  position: relative;
}

.slide {
  width: 100%;
  border-radius: 8px;
  transition: opacity 1s ease-in-out;
}

/* Slideshow Controls */
.slideshow-container {
  position: relative;
}

.prev, .next {
  cursor: pointer;
  position: absolute;
  top: 50%;
  padding: 16px;
  color: white;
  font-weight: bold;
  font-size: 24px;
  transition: 0.3s;
  user-select: none;
  background-color: rgba(0, 0, 0, 0.5);
  border-radius: 50%;
}

.prev:hover, .next:hover {
  background-color: rgba(0,0,0,0.8);
}

.prev {
  left: 10px;
  transform: translateY(-50%);
}

.next {
  right: 10px;
  transform: translateY(-50%);
}


/* Portfolio */
.portfolio {
  padding: 2rem;
  text-align: center;
}

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.portfolio-item {
  background: white;
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 6px 16px rgba(0,0,0,0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.portfolio-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 24px rgba(0,0,0,0.2);
}

.portfolio-item img {
  width: 100%;
  border-radius: 8px;
}

.portfolio-item h3 {
  margin-top: 1rem;
  color: #004c97;
}

.about-banner {
  background-image: url('/images/hero.png'); /* Replace with your image */
  background-size: cover;
  background-position: center;
  color: white;
  padding: 100px 20px;
  text-align: center;
  position: relative;
}

.about-banner::after {
  content: "";
  background-color: rgba(0, 0, 0, 0.5); /* Dark overlay */
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  z-index: 0;
}

.about-banner-content {
  position: relative;
  z-index: 1;
  max-width: 800px;
  margin: 0 auto;
}

.about-text {
  padding: 3rem 2rem;
  background-color: #f9f9f9;
  color: #333;
}

.about-text .container {
  max-width: 800px;
  margin: auto;
}

.about-text h2 {
  color: #004c97;
  margin-top: 2rem;
}


