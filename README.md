<Salman Mangalgiri>
<html lang="en">
<head>
    <!-- =========================
         BASIC WEBSITE SETTINGS
    ========================== -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Salman Mangalgiri | Student Portfolio</title>

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>

        /* =========================
           ROOT COLORS
        ========================== */
        :root{
            --bg-color:#f5f7fb;
            --text-color:#1f1f1f;
            --card-color:#ffffff;
            --primary:#6a11cb;
            --secondary:#2575fc;
            --shadow:0 10px 25px rgba(0,0,0,0.1);
        }

        /* DARK MODE COLORS */
        body.dark-mode{
            --bg-color:#0f172a;
            --text-color:#ffffff;
            --card-color:#1e293b;
            --primary:#8b5cf6;
            --secondary:#3b82f6;
            --shadow:0 10px 25px rgba(0,0,0,0.4);
        }

        /* =========================
           GLOBAL STYLES
        ========================== */
        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
            scroll-behavior:smooth;
        }

        body{
            font-family:'Poppins',sans-serif;
            background:var(--bg-color);
            color:var(--text-color);
            transition:0.4s ease;
        }

        a{
            text-decoration:none;
        }

        img{
            width:100%;
            display:block;
        }

        section{
            padding:80px 10%;
        }

        h2{
            text-align:center;
            font-size:2.5rem;
            margin-bottom:50px;
            color:var(--primary);
        }

        /* =========================
           NAVBAR
        ========================== */
        nav{
            width:100%;
            position:fixed;
            top:0;
            left:0;
            z-index:1000;
            background:rgba(255,255,255,0.1);
            backdrop-filter:blur(10px);
            padding:15px 10%;
            display:flex;
            justify-content:space-between;
            align-items:center;
        }

        body.dark-mode nav{
            background:rgba(15,23,42,0.7);
        }

        .logo{
            font-size:1.5rem;
            font-weight:700;
            color:var(--primary);
        }

        .nav-links{
            display:flex;
            gap:25px;
        }

        .nav-links a{
            color:var(--text-color);
            font-weight:500;
            transition:0.3s;
        }

        .nav-links a:hover{
            color:var(--primary);
        }

        /* DARK MODE BUTTON */
        .toggle-btn{
            padding:10px 16px;
            border:none;
            border-radius:30px;
            cursor:pointer;
            background:linear-gradient(to right,var(--primary),var(--secondary));
            color:white;
            font-weight:600;
        }

        /* =========================
           HOME SECTION
        ========================== */
        .home{
            min-height:100vh;
            display:flex;
            justify-content:center;
            align-items:center;
            gap:60px;
            flex-wrap:wrap;
            background:linear-gradient(135deg,var(--primary),var(--secondary));
            color:white;
        }

        .home-text{
            max-width:600px;
        }

        .home-text h1{
            font-size:3.5rem;
            margin-bottom:20px;
        }

        .home-text p{
            font-size:1.1rem;
            line-height:1.8;
            margin-bottom:30px;
        }

        .btn{
            display:inline-block;
            padding:14px 28px;
            border-radius:40px;
            background:white;
            color:var(--primary);
            font-weight:600;
            transition:0.3s ease;
        }

        .btn:hover{
            transform:translateY(-5px);
            box-shadow:var(--shadow);
        }

        .profile-img{
            width:320px;
            height:320px;
            border-radius:50%;
            overflow:hidden;
            border:6px solid rgba(255,255,255,0.4);
            box-shadow:var(--shadow);
        }

        /* =========================
           CARDS
        ========================== */
        .card-container{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
            gap:30px;
        }

        .card{
            background:var(--card-color);
            padding:30px;
            border-radius:20px;
            box-shadow:var(--shadow);
            transition:0.4s;
        }

        .card:hover{
            transform:translateY(-10px);
        }

        .card h3{
            margin-bottom:15px;
            color:var(--primary);
        }

        /* =========================
           ACHIEVEMENTS SECTION
        ========================== */
        .achievement-card img{
            border-radius:15px;
            margin-bottom:15px;
            height:200px;
            object-fit:cover;
        }

        /* =========================
           PROJECTS
        ========================== */
        .project-card img{
            height:220px;
            object-fit:cover;
            border-radius:15px;
            margin-bottom:15px;
        }

        .project-btn{
            margin-top:15px;
            display:inline-block;
            background:linear-gradient(to right,var(--primary),var(--secondary));
            color:white;
            padding:12px 22px;
            border-radius:30px;
            transition:0.3s;
        }

        .project-btn:hover{
            transform:scale(1.05);
        }

        /* =========================
           GALLERY
        ========================== */
        .gallery-grid{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
            gap:20px;
        }

        .gallery-grid img{
            border-radius:15px;
            cursor:pointer;
            transition:0.4s;
            height:220px;
            object-fit:cover;
        }

        .gallery-grid img:hover{
            transform:scale(1.05);
        }

        /* LIGHTBOX */
        .lightbox{
            position:fixed;
            top:0;
            left:0;
            width:100%;
            height:100%;
            background:rgba(0,0,0,0.9);
            display:none;
            justify-content:center;
            align-items:center;
            z-index:2000;
        }

        .lightbox img{
            max-width:90%;
            max-height:90%;
            border-radius:20px;
        }

        /* =========================
           CONTACT SECTION
        ========================== */
        .contact-box{
            text-align:center;
            background:var(--card-color);
            padding:40px;
            border-radius:20px;
            box-shadow:var(--shadow);
        }

        .contact-box p{
            margin:15px 0;
            font-size:1.1rem;
        }

        .contact-box a{
            color:var(--primary);
            font-weight:600;
        }

        /* =========================
           FOOTER
        ========================== */
        footer{
            text-align:center;
            padding:25px;
            background:linear-gradient(to right,var(--primary),var(--secondary));
            color:white;
        }

        /* =========================
           ANIMATIONS
        ========================== */
        .fade-in{
            opacity:0;
            transform:translateY(30px);
            transition:all 1s ease;
        }

        .fade-in.show{
            opacity:1;
            transform:translateY(0);
        }

        /* =========================
           RESPONSIVE DESIGN
        ========================== */
        @media(max-width:768px){

            nav{
                flex-direction:column;
                gap:15px;
            }

            .nav-links{
                flex-wrap:wrap;
                justify-content:center;
            }

            .home-text h1{
                font-size:2.5rem;
            }

            .profile-img{
                width:250px;
                height:250px;
            }

            section{
                padding:70px 7%;
            }
        }

    </style>
</head>

<body>

<!-- =========================
     NAVBAR
========================== -->
<nav>

    <div class="logo">Salman Portfolio</div>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#achievements">Achievements</a>
        <a href="#projects">Projects</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </div>

    <button class="toggle-btn" onclick="toggleDarkMode()">Dark Mode</button>

</nav>

<!-- =========================
     HOME SECTION
========================== -->
<section class="home" id="home">

    <div class="home-text fade-in">
        <h1>Salman Mangalgiri</h1>

        <p>
            Passionate BBA FinTech student with strong interest in AI,
            finance, technology, and innovation. Dedicated to building
            impactful projects and continuously learning new skills.
        </p>

        <a href="#" class="btn">Download Resume</a>
    </div>

    <div class="profile-img fade-in">
        <!-- PLACEHOLDER IMAGE -->
        <img src="https://via.placeholder.com/400" alt="Profile Photo">
    </div>

</section>

<!-- =========================
     ABOUT SECTION
========================== -->
<section id="about">

    <h2 class="fade-in">About Me</h2>

    <div class="card-container">

        <div class="card fade-in">
            <h3>Education</h3>
            <p>
                Pursuing BBA in FinTech at MIT World Peace University.
                Preparing for CFA certification and building expertise
                in finance, AI, and business technology.
            </p>
        </div>

        <div class="card fade-in">
            <h3>Interests</h3>
            <p>
                Artificial Intelligence, Fitness, Finance,
                UI/UX Design, Web Development,
                Entrepreneurship, and Data Analytics.
            </p>
        </div>

        <div class="card fade-in">
            <h3>Career Goals</h3>
            <p>
                To become a skilled finance and technology professional,
                combining AI and business analytics to create innovative
                real-world solutions.
            </p>
        </div>

        <div class="card fade-in">
            <h3>Strengths</h3>
            <p>
                Leadership, creativity, communication skills,
                teamwork, adaptability, problem-solving,
                and continuous learning mindset.
            </p>
        </div>

    </div>

</section>

<!-- =========================
     ACHIEVEMENTS SECTION
========================== -->
<section id="achievements">

    <h2 class="fade-in">Achievements & Certificates</h2>

    <div class="card-container">

        <div class="card achievement-card fade-in">
            <img src="https://via.placeholder.com/500x300" alt="Coursera Certificate">

            <h3>Coursera Certificates</h3>

            <p>
                Completed multiple online courses related to
                AI, business analytics, and professional development.
            </p>
        </div>

        <div class="card achievement-card fade-in">
            <img src="https://via.placeholder.com/500x300" alt="Netacad Certificate">

            <h3>Netacad Certificates</h3>

            <p>
                Earned certifications in networking,
                cybersecurity, and technical learning programs.
            </p>
        </div>

        <div class="card achievement-card fade-in">
            <img src="https://via.placeholder.com/500x300" alt="Yuva AI Certificate">

            <h3>Yuva AI Certificates</h3>

            <p>
                Successfully completed AI and innovation
                workshops focused on future technologies.
            </p>
        </div>

    </div>

</section>

<!-- =========================
     PROJECTS SECTION
========================== -->
<section id="projects">

    <h2 class="fade-in">Projects</h2>

    <div class="card-container">

        <!-- AI4A PROJECT -->
        <div class="card project-card fade-in">

            <img src="https://via.placeholder.com/600x350" alt="AI4A Project">

            <h3>AI4A Project</h3>

            <p>
                AI-powered project focused on solving real-world
                problems using machine learning and intelligent systems.
            </p>

            <a href="#" class="project-btn">View Project</a>

        </div>

        <!-- DESIGN THINKING -->
        <div class="card project-card fade-in">

            <img src="https://via.placeholder.com/600x350" alt="Design Thinking">

            <h3>Design Thinking Project</h3>

            <p>
                Human-centered innovation project using
                creative problem-solving and strategic thinking methods.
            </p>

            <a href="#" class="project-btn">View Project</a>

        </div>

        <!-- EXTRA PROJECT -->
        <div class="card project-card fade-in">

            <img src="https://via.placeholder.com/600x350" alt="Fitness Website">

            <h3>Fitness & Nutrition Website</h3>

            <p>
                Developed a responsive fitness website with
                workout tracking, nutrition calculator,
                and modern UI design.
            </p>

            <a href="#" class="project-btn">View Project</a>

        </div>

    </div>

</section>

<!-- =========================
     GALLERY SECTION
========================== -->
<section id="gallery">

    <h2 class="fade-in">Gallery</h2>

    <div class="gallery-grid">

        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">
        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">
        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">
        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">
        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">
        <img src="https://via.placeholder.com/400" alt="" onclick="openLightbox(this)">

    </div>

</section>

<!-- LIGHTBOX -->
<div class="lightbox" id="lightbox" onclick="closeLightbox()">
    <img id="lightbox-img" src="">
</div>

<!-- =========================
     CONTACT SECTION
========================== -->
<section id="contact">

    <h2 class="fade-in">Contact Me</h2>

    <div class="contact-box fade-in">

        <p>
            📧 Email:
            <a href="mailto:salmanssm77@gmail.com">
                salmanssm77@gmail.com
            </a>
        </p>

        <p>
            📱 Phone:
            <a href="tel:9518784021">
                9518784021
            </a>
        </p>

        <p>
            💼 LinkedIn:
            <a href="https://www.linkedin.com/in/salman-ssm-770b95371?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app" target="_blank">
                View Profile
            </a>
        </p>

    </div>

</section>

<!-- =========================
     FOOTER
========================== -->
<footer>
    <p>© 2026 Salman Mangalgiri | Student Portfolio Website</p>
</footer>

<!-- =========================
     JAVASCRIPT
========================== -->
<script>

    // =========================
    // DARK MODE TOGGLE
    // =========================
    function toggleDarkMode(){
        document.body.classList.toggle("dark-mode");
    }

    // =========================
    // LIGHTBOX GALLERY
    // =========================
    function openLightbox(image){
        document.getElementById("lightbox").style.display = "flex";
        document.getElementById("lightbox-img").src = image.src;
    }

    function closeLightbox(){
        document.getElementById("lightbox").style.display = "none";
    }

    // =========================
    // SCROLL ANIMATION
    // =========================
    const fadeElements = document.querySelectorAll('.fade-in');

    function showOnScroll(){

        fadeElements.forEach(element => {

            const elementTop = element.getBoundingClientRect().top;

            if(elementTop < window.innerHeight - 100){
                element.classList.add('show');
            }

        });

    }

    window.addEventListener('scroll', showOnScroll);

    showOnScroll();

</script>

</body>
</html>
