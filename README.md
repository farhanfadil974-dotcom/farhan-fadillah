<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Portofolio Saya</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --primary: #2c3e50;
      --secondary: #34495e;
      --accent: #3498db;
      --light: #ecf0f1;
      --dark: #2c3e50;
      --success: #2ecc71;
      --text: #333;
      --text-light: #777;
      --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
      --transition: all 0.3s ease;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      line-height: 1.6;
      background: #f4f4f9;
      color: var(--text);
      scroll-behavior: smooth;
    }

    /* Header & Navigation */
    header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
      color: white;
      text-align: center;
      padding: 80px 20px;
      position: relative;
      overflow: hidden;
    }

    header::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1440 320'%3E%3Cpath fill='%23ffffff' fill-opacity='0.1' d='M0,224L48,213.3C96,203,192,181,288,160C384,139,480,117,576,122.7C672,128,768,160,864,170.7C960,181,1056,171,1152,165.3C1248,160,1344,160,1392,160L1440,160L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z'%3E%3C/path%3E%3C/svg%3E");
      background-size: cover;
      background-position: bottom;
      opacity: 0.1;
    }

    header h1 {
      margin: 0;
      font-size: 3rem;
      font-weight: 700;
      letter-spacing: 1px;
      position: relative;
      z-index: 1;
    }

    header p {
      margin-top: 15px;
      font-size: 1.3rem;
      opacity: 0.9;
      position: relative;
      z-index: 1;
    }

    .profile-img {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      object-fit: cover;
      margin: 0 auto 20px;
      border: 5px solid rgba(255, 255, 255, 0.3);
      box-shadow: var(--shadow);
    }

    nav {
      background: var(--secondary);
      display: flex;
      justify-content: center;
      padding: 15px;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    }

    nav a {
      color: white;
      text-decoration: none;
      margin: 0 20px;
      font-weight: 600;
      padding: 8px 15px;
      border-radius: 30px;
      transition: var(--transition);
    }

    nav a:hover, nav a.active {
      background: rgba(255, 255, 255, 0.1);
      transform: translateY(-2px);
    }

    /* Sections */
    section {
      padding: 60px 20px;
      max-width: 1100px;
      margin: auto;
    }

    .section-title {
      text-align: center;
      margin-bottom: 40px;
      color: var(--primary);
      position: relative;
      padding-bottom: 15px;
    }

    .section-title::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 80px;
      height: 4px;
      background: var(--accent);
      border-radius: 2px;
    }

    /* Cards */
    .card {
      background: white;
      padding: 30px;
      margin: 20px 0;
      border-radius: 10px;
      box-shadow: var(--shadow);
      transition: var(--transition);
    }

    .card:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
    }

    /* About Section */
    .about-content {
      display: flex;
      flex-wrap: wrap;
      gap: 30px;
      align-items: center;
    }

    .about-text {
      flex: 1;
      min-width: 300px;
    }

    .skills {
      flex: 1;
      min-width: 300px;
    }

    .skill-bar {
      margin-bottom: 15px;
    }

    .skill-name {
      display: flex;
      justify-content: space-between;
      margin-bottom: 5px;
    }

    .skill-level {
      height: 8px;
      background: #e0e0e0;
      border-radius: 4px;
      overflow: hidden;
    }

    .skill-value {
      height: 100%;
      background: var(--accent);
      border-radius: 4px;
    }

    /* Portfolio Section */
    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 25px;
    }

    .project-card {
      background: #fff;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: var(--shadow);
      transition: var(--transition);
    }

    .project-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 10px 20px rgba(0, 0, 0, 0.15);
    }

    .project-img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .project-content {
      padding: 20px;
    }

    .project-title {
      font-size: 1.3rem;
      margin-bottom: 10px;
      color: var(--primary);
    }

    .project-desc {
      color: var(--text-light);
      margin-bottom: 15px;
    }

    .project-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 15px;
    }

    .tag {
      background: var(--light);
      padding: 5px 10px;
      border-radius: 20px;
      font-size: 0.8rem;
      color: var(--text-light);
    }

    .project-links {
      display: flex;
      gap: 10px;
    }

    .project-links a {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 8px 15px;
      background: var(--accent);
      color: white;
      text-decoration: none;
      border-radius: 5px;
      transition: var(--transition);
    }

    .project-links a:hover {
      background: var(--primary);
      transform: translateY(-2px);
    }

    /* Contact Section */
    .contact-content {
      display: flex;
      flex-wrap: wrap;
      gap: 40px;
    }

    .contact-info {
      flex: 1;
      min-width: 300px;
    }

    .contact-info p {
      margin-bottom: 15px;
      display: flex;
      align-items: center;
    }

    .contact-info i {
      margin-right: 10px;
      color: var(--accent);
      font-size: 1.2rem;
      width: 25px;
    }

    .social-links {
      display: flex;
      gap: 15px;
      margin-top: 20px;
    }

    .social-links a {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 40px;
      height: 40px;
      background: var(--accent);
      color: white;
      border-radius: 50%;
      text-decoration: none;
      transition: var(--transition);
    }

    .social-links a:hover {
      background: var(--primary);
      transform: translateY(-3px);
    }

    .contact-form {
      flex: 1;
      min-width: 300px;
    }

    .form-group {
      margin-bottom: 20px;
    }

    .form-group label {
      display: block;
      margin-bottom: 8px;
      font-weight: 600;
    }

    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 12px 15px;
      border: 1px solid #ddd;
      border-radius: 5px;
      font-family: inherit;
      font-size: 1rem;
      transition: var(--transition);
    }

    .form-group input:focus,
    .form-group textarea:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
    }

    .form-group textarea {
      min-height: 120px;
      resize: vertical;
    }

    button {
      background: var(--accent);
      color: white;
      border: none;
      padding: 12px 25px;
      border-radius: 5px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
    }

    button:hover {
      background: var(--primary);
      transform: translateY(-2px);
    }

    /* Footer */
    footer {
      background: var(--dark);
      color: white;
      text-align: center;
      padding: 30px 20px;
      margin-top: 40px;
    }

    .back-to-top {
      position: fixed;
      bottom: 30px;
      right: 30px;
      width: 50px;
      height: 50px;
      background: var(--accent);
      color: white;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      box-shadow: var(--shadow);
      opacity: 0;
      visibility: hidden;
      transition: var(--transition);
    }

    .back-to-top.visible {
      opacity: 1;
      visibility: visible;
    }

    .back-to-top:hover {
      background: var(--primary);
      transform: translateY(-3px);
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      header h1 {
        font-size: 2.2rem;
      }
      
      header p {
        font-size: 1.1rem;
      }
      
      nav {
        flex-wrap: wrap;
      }
      
      nav a {
        margin: 5px;
      }
      
      .section-title {
        font-size: 1.8rem;
      }
    }

    /* Animations */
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

    .animate {
      animation: fadeIn 1s ease forwards;
    }

    .delay-1 {
      animation-delay: 0.2s;
    }

    .delay-2 {
      animation-delay: 0.4s;
    }

    .delay-3 {
      animation-delay: 0.6s;
    }
  </style>
</head>
<body>
  <header id="home">
    <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=300&q=80" alt="Profile" class="profile-img">
    <h1>Nama Kamu</h1>
    <p>Web Developer | Designer | Content Creator</p>
  </header>

  <nav>
    <a href="#home" class="active">Home</a>
    <a href="#tentang">Tentang</a>
    <a href="#portofolio">Portofolio</a>
    <a href="#kontak">Kontak</a>
  </nav>

  <section id="tentang">
    <h2 class="section-title">Tentang Saya</h2>
    <div class="card animate">
      <div class="about-content">
        <div class="about-text">
          <h3>Halo! Saya seorang Web Developer</h3>
          <p>
            Saya adalah seorang web developer yang berfokus pada pembuatan website modern, responsif, dan menarik. 
            Saya memiliki pengalaman dalam HTML, CSS, JavaScript, dan berbagai framework modern.
          </p>
          <p>
            Saya sangat passionate dalam menciptakan pengalaman pengguna yang menarik dan fungsional. 
            Setiap proyek adalah kesempatan untuk belajar dan berkembang.
          </p>
        </div>
        <div class="skills">
          <h3>Skills</h3>
          <div class="skill-bar">
            <div class="skill-name">
              <span>HTML/CSS</span>
              <span>90%</span>
            </div>
            <div class="skill-level">
              <div class="skill-value" style="width: 90%;"></div>
            </div>
          </div>
          <div class="skill-bar">
            <div class="skill-name">
              <span>JavaScript</span>
              <span>85%</span>
            </div>
            <div class="skill-level">
              <div class="skill-value" style="width: 85%;"></div>
            </div>
          </div>
          <div class="skill-bar">
            <div class="skill-name">
              <span>UI/UX Design</span>
              <span>75%</span>
            </div>
            <div class="skill-level">
              <div class="skill-value" style="width: 75%;"></div>
            </div>
          </div>
          <div class="skill-bar">
            <div class="skill-name">
              <span>React</span>
              <span>80%</span>
            </div>
            <div class="skill-level">
              <div class="skill-value" style="width: 80%;"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="portofolio">
    <h2 class="section-title">Proyek Saya</h2>
    <div class="projects">
      <div class="project-card animate">
        <img src="https://source.unsplash.com/400x250/?website,design" alt="Project 1" class="project-img">
        <div class="project-content">
          <h3 class="project-title">Website Perusahaan</h3>
          <p class="project-desc">Website perusahaan modern dengan desain responsif untuk bisnis kecil.</p>
          <div class="project-tags">
            <span class="tag">HTML</span>
            <span class="tag">CSS</span>
            <span class="tag">JavaScript</span>
          </div>
          <div class="project-links">
            <a href="#"><i class="fas fa-eye"></i> Demo</a>
            <a href="#"><i class="fab fa-github"></i> Code</a>
          </div>
        </div>
      </div>
      <div class="project-card animate delay-1">
        <img src="https://source.unsplash.com/400x250/?app,design" alt="Project 2" class="project-img">
        <div class="project-content">
          <h3 class="project-title">Aplikasi E-Commerce</h3>
          <p class="project-desc">Aplikasi e-commerce dengan fitur keranjang belanja dan pembayaran.</p>
          <div class="project-tags">
            <span class="tag">React</span>
            <span class="tag">Node.js</span>
            <span class="tag">MongoDB</span>
          </div>
          <div class="project-links">
            <a href="#"><i class="fas fa-eye"></i> Demo</a>
            <a href="#"><i class="fab fa-github"></i> Code</a>
          </div>
        </div>
      </div>
      <div class="project-card animate delay-2">
        <img src="https://source.unsplash.com/400x250/?dashboard,ui" alt="Project 3" class="project-img">
        <div class="project-content">
          <h3 class="project-title">Dashboard Admin</h3>
          <p class="project-desc">Dashboard admin dengan grafik dan analitik untuk monitoring data.</p>
          <div class="project-tags">
            <span class="tag">Vue.js</span>
            <span class="tag">Firebase</span>
            <span class="tag">Chart.js</span>
          </div>
          <div class="project-links">
            <a href="#"><i class="fas fa-eye"></i> Demo</a>
            <a href="#"><i class="fab fa-github"></i> Code</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="kontak">
    <h2 class="section-title">Kontak</h2>
    <div class="card animate">
      <div class="contact-content">
        <div class="contact-info">
          <h3>Mari Terhubung</h3>
          <p><i class="fas fa-envelope"></i> emailkamu@example.com</p>
          <p><i class="fas fa-phone"></i> +62 812 3456 7890</p>
          <p><i class="fas fa-map-marker-alt"></i> Kota, Negara</p>
          
          <div class="social-links">
            <a href="#"><i class="fab fa-instagram"></i></a>
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-github"></i></a>
            <a href="#"><i class="fab fa-twitter"></i></a>
          </div>
        </div>
        
        <div class="contact-form">
          <h3>Kirim Pesan</h3>
          <form id="contactForm">
            <div class="form-group">
              <label for="name">Nama</label>
              <input type="text" id="name" required>
            </div>
            <div class="form-group">
              <label for="email">Email</label>
              <input type="email" id="email" required>
            </div>
            <div class="form-group">
              <label for="message">Pesan</label>
              <textarea id="message" required></textarea>
            </div>
            <button type="submit">Kirim Pesan</button>
          </form>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <p>&copy; 2025 Portofolio Saya. Dibuat dengan ❤</p>
  </footer>

  <a href="#home" class="back-to-top" id="backToTop">
    <i class="fas fa-arrow-up"></i>
  </a>

  <script>
    // Back to top button
    const backToTopButton = document.getElementById('backToTop');
    
    window.addEventListener('scroll', () => {
      if (window.pageYOffset > 300) {
        backToTopButton.classList.add('visible');
      } else {
        backToTopButton.classList.remove('visible');
      }
    });
    
    // Smooth scroll for navigation links
    document.querySelectorAll('nav a').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        e.preventDefault();
        
        const targetId = this.getAttribute('href');
        const targetElement = document.querySelector(targetId);
        
        window.scrollTo({
          top: targetElement.offsetTop,
          behavior: 'smooth'
        });
        
        // Update active class
        document.querySelectorAll('nav a').forEach(a => a.classList.remove('active'));
        this.classList.add('active');
      });
    });
    
    // Form submission
    document.getElementById('contactForm').addEventListener('submit', function(e) {
      e.preventDefault();
      
      // Simulate form submission
      const button = this.querySelector('button');
      const originalText = button.textContent;
      
      button.textContent = 'Mengirim...';
      button.disabled = true;
      
      setTimeout(() => {
        alert('Pesan terkirim! Terima kasih telah menghubungi saya.');
        this.reset();
        button.textContent = originalText;
        button.disabled = false;
      }, 1500);
    });
    
    // Animation on scroll
    const observerOptions = {
      root: null,
      rootMargin: '0px',
      threshold: 0.1
    };
    
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('animate');
        }
      });
    }, observerOptions);
    
    document.querySelectorAll('.card, .project-card').forEach(el => {
      observer.observe(el);
    });
  </script>
</body>
</html>
