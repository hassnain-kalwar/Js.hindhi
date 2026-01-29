* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
}

/* Navbar starts here  */

nav {
    backdrop-filter: blur(10px);
    background: rgba(255, 255, 255, 0.1);
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.navbar-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo-section {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.logo-section h1 {
    color: white;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: 0.5px;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-links a {
    color: rgba(255, 255, 255, 0.9);
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s ease;
}

.nav-links a:hover {
    color: lightgray;
}



/* hero ---section */




.hero {
    padding: 4rem 2rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.hero-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 3rem;
}

.hero-content {
    flex: 1;
    color: white;
}

.hero-content h2 {
    font-size: 3rem;
    margin-bottom: 1rem;
    font-weight: 700;
}

.hero-content p {
    font-size: 1.2rem;
    margin-bottom: 2rem;
    opacity: 0.95;
}

.cta-button {
    background: white;
    color: #667eea;
    border: none;
    padding: 0.8rem 2rem;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 50px;
    cursor: pointer;
    transition: transform 0.3s ease;
}

.cta-button:hover {
    transform: scale(1.05);
}






/* ABout section  */




.about {
    padding: 4rem 2rem;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.about-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 3rem;
    flex-direction: column;
    flex-wrap: wrap;
}

.about-content {
    flex: 1;
    color: white;
    animation: fadeIn 1s ease-in-out;
}

.about-content h2 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
    font-weight: 700;
}

.about-content p {
    font-size: 1.2rem;
    margin-bottom: 2rem;
    opacity: 0.9;
}

.about-image {
    flex: 1;
    animation: fadeIn 1s ease-in-out;
}

.about-image img {
    width: 100%;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media (min-width: 768px) {
    .about-container {
        flex-direction: row;
    }
}



.dark-mode-toggle {
    background: rgba(255, 255, 255, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: white;
    font-size: 1.3rem;
    padding: 0.5rem 0.75rem;
    border-radius: 50%;
    cursor: pointer;
    transition: all 0.3s ease;
}

.dark-mode-toggle:hover {
    background: rgba(255, 255, 255, 0.3);
    transform: scale(1.1);
}

:root[data-theme='dark'] {
    --bg-primary: #1a1a1a;
    --bg-secondary: #2d2d2d;
    --text-primary: #e0e0e0;
    --text-secondary: rgba(224, 224, 224, 0.7);
}

:root[data-theme='dark'] body {
    background: #1a1a1a;
    color: var(--text-primary);
}

:root[data-theme='dark'] nav {
    background: rgba(45, 45, 45, 0.6);
    border-bottom-color: rgba(255, 255, 255, 0.1);
}

:root[data-theme='dark'] .hero,
:root[data-theme='dark'] .testimonials,
:root[data-theme='dark'] .gallery {
    background: linear-gradient(135deg, #2d2d2d 0%, #1f1f1f 100%);
}

:root[data-theme='dark'] .about,
:root[data-theme='dark'] .menu,
:root[data-theme='dark'] .contact {
    background: rgba(45, 45, 45, 0.4);
}

:root[data-theme='dark'] .menu-card,
:root[data-theme='dark'] .testimonial-card {
    background: rgba(255, 255, 255, 0.08);
}

:root[data-theme='dark'] input,
:root[data-theme='dark'] textarea {
    background: rgba(255, 255, 255, 0.1) !important;
    color: var(--text-primary);
    border: 1px solid rgba(255, 255, 255, 0.2);
}

:root[data-theme='dark'] .footer {
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 100%);
}

html {
    scroll-behavior: smooth;
}

section {
    opacity: 0;
    transform: translateY(30px);
    animation: slideInUp 0.8s ease-out forwards;
}

section:nth-child(1) {
    animation-delay: 0.1s;
}

section:nth-child(2) {
    animation-delay: 0.2s;
}

section:nth-child(3) {
    animation-delay: 0.3s;
}

section:nth-child(4) {
    animation-delay: 0.4s;
}

section:nth-child(5) {
    animation-delay: 0.5s;
}

@keyframes slideInUp {
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* Mobile-first responsive design */
@media (max-width: 480px) {
    body {
        font-size: 14px;
    }

    nav {
        padding: 0.75rem 1rem;
    }

    .navbar-container {
        flex-direction: column;
        gap: 1rem;
    }

    .nav-links {
        gap: 1rem;
        font-size: 0.9rem;
    }

    .hero-container {
        flex-direction: column;
        gap: 1.5rem;
        padding: 2rem 1rem;
    }

    .hero-content h2 {
        font-size: 1.8rem;
    }

    .hero-content p {
        font-size: 1rem;
    }

    .about-container {
        padding: 2rem 1rem;
    }

    .about-content h2 {
        font-size: 1.8rem;
    }

    .menu-container h2,
    .testimonials-container h2,
    .gallery-container h2,
    .contact-container h2 {
        font-size: 1.8rem;
    }

    .menu-cards,
    .testimonial-cards,
    .gallery-grid {
        grid-template-columns: 1fr;
        gap: 1.5rem;
    }

    .testimonial-card {
        flex: 1 1 100%;
    }

    .contact-form {
        gap: 1rem;
    }

    .form-group input,
    .form-group textarea {
        font-size: 16px;
    }
}


@media (max-width: 768px) {

    .hero-container,
    .about-container {
        gap: 1.5rem;
        padding: 2rem 1rem;
    }

    .gallery-item {
        height: 250px;
    }

    .footer-content {
        grid-template-columns: 1fr;
    }
}

@media (min-width: 769px) and (max-width: 1024px) {
    .nav-links {
        gap: 1.5rem;
    }

    .menu-cards,
    .gallery-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Prevent overflow */
* {
    max-width: 100%;
}

img {
    display: block;
    max-width: 100%;
    height: auto;
}



/* menu starats here  */
.menu {
    padding: 4rem 2rem;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
}

.menu-container {
    max-width: 1200px;
    margin: 0 auto;
}

.menu-container h2 {
    text-align: center;
    font-size: 2.5rem;
    color: white;
    margin-bottom: 3rem;
    font-weight: 700;
}

.menu-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.menu-card {
    background: rgba(255, 255, 255, 0.15);
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
    transition: transform 0.3s ease;
    text-align: center;
    color: white;
}

.menu-card:hover {
    transform: translateY(-10px);
}

.menu-card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
}

.menu-card h3 {
    font-size: 1.5rem;
    margin: 1.5rem 1rem 0.5rem;
    font-weight: 600;
}

.menu-card p {
    font-size: 0.95rem;
    margin: 0.5rem 1rem;
    opacity: 0.9;
}

.price {
    display: block;
    font-size: 1.3rem;
    font-weight: 700;
    color: #ffd700;
    margin: 1rem 1rem 1.5rem;
}

@media (max-width: 768px) {
    .menu-cards {
        grid-template-columns: 1fr;
    }
}






/* Testimonilas starts here  */

.testimonials {
    padding: 4rem 2rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
}

.testimonials-container {
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
}

.testimonials-container h2 {
    font-size: 2.5rem;
    margin-bottom: 3rem;
    font-weight: 700;
}

.testimonial-cards {
    display: flex;
    justify-content: space-between;
    gap: 2rem;
    flex-wrap: wrap;
}

.testimonial-card {
    background: rgba(255, 255, 255, 0.15);
    border-radius: 10px;
    padding: 2rem;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
    flex: 1 1 calc(33% - 2rem);
    min-width: 280px;
    transition: transform 0.3s ease;
}

.testimonial-card:hover {
    transform: translateY(-5px);
}

.profile {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-bottom: 1.5rem;
}

.profile img {
    width: 65px;
    height: 60px;
    border-radius: 50%;
    object-fit: cover;
}

.profile-info {
    text-align: left;
}

.profile-info h3 {
    font-size: 1.1rem;
    margin: 0;
    font-weight: 600;
}

.profile-info p {
    font-size: 0.9rem;
    opacity: 0.8;
    margin: 0;
}

.stars {
    margin-bottom: 1rem;
    font-size: 1.2rem;
    color: #ffd700;
}

.review {
    font-size: 0.95rem;
    line-height: 1.6;
    opacity: 0.9;
}

@media (max-width: 768px) {
    .testimonial-cards {
        flex-direction: column;
    }

    .testimonial-card {
        flex: 1 1 100%;
    }
}


/*  Galllery sections starts here  */

.gallery {
    padding: 4rem 2rem;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.gallery-container {
    max-width: 1200px;
    margin: 0 auto;
}

.gallery-container h2 {
    text-align: center;
    font-size: 2.5rem;
    color: white;
    margin-bottom: 3rem;
    font-weight: 700;
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 2rem;
}

.gallery-item {
    position: relative;
    overflow: hidden;
    border-radius: 15px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    height: 300px;
    cursor: pointer;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
}

.gallery-item:hover img {
    transform: scale(1.1) rotate(0deg);
}

.overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.6);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.4s ease;
}

.gallery-item:hover .overlay {
    opacity: 1;
}

.overlay h3 {
    color: white;
    font-size: 1.8rem;
    font-weight: 600;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}





/* Contact wala form  */


.contact {
    padding: 4rem 2rem;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
}

.contact-container {
    max-width: 600px;
    margin: 0 auto;
    text-align: center;
}

.contact-container h2 {
    font-size: 2.5rem;
    color: white;
    margin-bottom: 0.5rem;
    font-weight: 700;
}

.contact-subtitle {
    color: rgba(255, 255, 255, 0.9);
    font-size: 1.1rem;
    margin-bottom: 2rem;
}

.contact-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.form-group {
    display: flex;
    flex-direction: column;
    text-align: left;
}

.form-group label {
    color: white;
    font-weight: 600;
    margin-bottom: 0.5rem;
}

.form-group input,
.form-group textarea {
    padding: 0.75rem;
    border: none;
    border-radius: 8px;
    font-family: inherit;
    font-size: 1rem;
    background: rgba(255, 255, 255, 0.95);
    transition: box-shadow 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
    outline: none;
    box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.3);
}

.submit-button {
    background: white;
    color: #667eea;
    border: none;
    padding: 0.9rem 2rem;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 50px;
    cursor: pointer;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    margin-top: 1rem;
}

.submit-button:hover {
    transform: scale(1.05);
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

@media (max-width: 768px) {
    .contact-container h2 {
        font-size: 2rem;
    }
}




/* Footer starts here  */
.footer {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    padding: 3rem 2rem 1rem;
    margin-top: 2rem;
}

.footer-container {
    max-width: 1200px;
    margin: 0 auto;
}

.footer-content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 2rem;
    margin-bottom: 2rem;
}

.footer-section h3,
.footer-section h4 {
    font-size: 1.2rem;
    margin-bottom: 1rem;
    font-weight: 600;
}

.footer-section p {
    opacity: 0.9;
    line-height: 1.6;
}

.footer-section ul {
    list-style: none;
}

.footer-section ul li {
    margin-bottom: 0.5rem;
}

.footer-section a {
    color: rgba(255, 255, 255, 0.9);
    text-decoration: none;
    transition: color 0.3s ease;
}

.footer-section a:hover {
    color: blue;
}

.social-icons {
    display: flex;
    gap: 1.5rem;
}

.social-icons a {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 50%;
    transition: background 0.3s ease, transform 0.3s ease;
}

.social-icons a:hover {
    background: rgba(255, 255, 255, 0.4);
    transform: translateY(-3px);
}


.social-boxs:hover {
    background: red;
}

.footer-divider {
    height: 1px;
    background: rgba(255, 255, 255, 0.2);
    margin: 2rem 0 1rem;
}

.footer-bottom {
    text-align: center;
    padding-bottom: 1rem;
    opacity: 0.8;
    font-size: 0.9rem;
}



@media (max-width: 768px) {
    .footer {
        padding: 2rem 1rem 1rem;
    }

    .footer-content {
        grid-template-columns: 1fr;
        gap: 1.5rem;
    }

    .social-icons {
        gap: 1rem;
    }
}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Educators | Shaping Future Leaders</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<style>
    :root {
    --primary: #2c3e50;
    --accent: #3498db;
    --soft-bg: #f8f9fa;
    --text: #333;
    --white: #ffffff;
    --transition: all 0.3s ease;
}

* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Roboto, sans-serif; }

body { background: var(--soft-bg); color: var(--text); line-height: 1.6; }

/* Sticky Navbar */

#navbar {
    backdrop-filter: blur(10px);
   
    background: linear-gradient(rgb(161 56 56 / 50%), rgb(87 68 192 / 50%)), url(https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1350&q=80);
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.navbar-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-links a {
    color: black;
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s ease;
}

.nav-links a:hover {
    color: lightgray;
}

.logo { font-size: 1.5rem; font-weight: 800; color: var(--primary); }
.logo span { color: var(--accent); }

/* .nav-links { display: flex; list-style: none; }
.nav-links li a { 
    text-decoration: none; 
    color: var(--primary); 
    margin-left: 2rem; 
    font-weight: 500;
    transition: var(--transition);
}
.nav-links li a:hover { color: var(--accent); } */

/* Hero Section */
.hero {
   height: 45vh;
   
      background: linear-gradient(rgb(76 64 64 / 50%), rgb(152 144 196 / 50%)), url(https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1350&q=80);
    background-size: cover;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
}

.hero h1 { font-size: 3.5rem; margin-bottom: 1rem; }

/* Responsive Form */
.modern-form {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    padding: 2rem;
    border-radius: 12px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.05);
}

.form-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
    margin-bottom: 15px;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 6px;
    outline: none;
}

/* Mobile Adjustments */
@media (max-width: 768px) {

 body {
        font-size: 14px;
    }

    nav {
        padding: 0.75rem 1rem;
    }

    .navbar-container {
        flex-direction: column;
        gap: 1rem;
    }

    .nav-links {
        gap: 1rem;
        /* font-size: 0.9rem; */
    }

   p{
        padding-bottom: 33px;
   }
    .form-grid { grid-template-columns: 1fr; }
        .hero h1 {
        font-size: 26px;
}

}

</style>
<body>
    <nav id="navbar">
        <div class="nav-container">
            <div class="logo">The <span>Educators</span></div>
            <div id="nav-links">
            <ul class="nav-links" >
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#academics">Academics</a></li>
                <li><a href="#facilities">Facilities</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            </div>
           
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Excellence in Education</h1>
            <p>Empowering students to achieve their full potential through innovation and values.</p>
            <div class="hero-btns">
                <a href="#contact" class="btn-primary">Admissions Open</a>
                <a href="#about" class="btn-secondary">Learn More</a>
            </div>
        </div>
    </section>

    <section id="admission-form" class="section">
        <div class="container">
            <h2 class="section-title">Inquiry Form</h2>
            <form id="inquiryForm" class="modern-form">
                <div class="form-grid">
                    <input type="text" id="fullName" placeholder="Student Full Name" required>
                    <input type="text" id="parentName" placeholder="Parent/Guardian Name" required>
                    <input type="email" id="email" placeholder="Email Address" required>
                    <input type="tel" id="phone" placeholder="Phone Number" required>
                    <select id="classLevel">
                        <option value="">Select Class Applying For</option>
                        <option value="primary">Primary</option>
                        <option value="secondary">Secondary</option>
                        <option value="higher">Higher Secondary</option>
                    </select>
                </div>
                <textarea id="message" rows="5" placeholder="Your Message"></textarea>
                <button type="submit" class="btn-submit">Submit Inquiry</button>
            </form>
            <div id="form-success" class="hidden">Thank you! Your inquiry has been sent to our team.</div>
        </div>
    </section>

    <footer>
        <div class="footer-content">
            <p>&copy; 2026 The Educators. All Rights Reserved.</p>
            <div class="socials">
                <a href="https://instagram.com/hvssnain_"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
            </div>
        </div>
    </footer>

    <script src="script.js">
     

    </script>
</body>
</html>
