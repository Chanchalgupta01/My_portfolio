# My_portfolio
HTML CODE
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <nav class="navbar">
        <h2 class="logo">Portfolio.</h2>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>

<!-- HOME -->
<section class="home" id="home">
    <div class="home-content">
        <h3>Hello, It's Me</h3>
        <h1>Chanchal Gupta</h1>
        <h3>And I'm a python developer <span class="typing"></span></h3>
        <p>I am a passionate web developer creating modern and responsive websites Enthusiastic and self-driven BTech (AIML) student with a strong passion for Python development, front-end web
development, and artificial intelligence. Experienced in building small-scale ML and NLP projects, exploring realworld applications through hands-on coding and experimentation. Known for quick learning, problem-solving
abilities, and a disciplined approach toward mastering emerging technologies. Actively working on projects,
improving technical depth, and aiming to build impactful, user-focused solutions with clean, efficient code.</p>
        <a href="#contact" class="btn">Hire Me</a>
    </div>

    <div class="home-img">
        <div class="glow-circle">
            <img src="profile.jpeg" alt="profile">
        </div>
    </div>
</section>

<!-- SERVICES -->
<section class="services reveal" id="services">
    <h2 class="section-title">My <span>Services</span></h2>
    <div class="services-container">
        <div class="service-box">
            <h3>UI / UX Design</h3>
            <p>Modern, clean and user-friendly designs.</p>
        </div>
        <div class="service-box">
            <h3>Web development</h3>
            <p>Responsive websites using latest technologies.</p>
        </div>
        <div class="service-box">
            <h3>pythone deveolper</h3>
            <p>Creative application Using python programming.</p>
        </div>
    </div>
</section>

<!-- SKILLS -->
<section class="skills reveal" id="skills">
    <h2 class="section-title">My <span>Skills</span></h2>

    <div class="skills-container">
        <div class="technical">
            <h3>Technical Skills</h3>
            <div class="skill"><span>HTML</span><div class="bar html"></div></div>
            <div class="skill"><span>CSS</span><div class="bar css"></div></div>
            <div class="skill"><span>JavaScript</span><div class="bar js"></div></div>
            <div class="skill"><span>Python</span><div class="bar py"></div></div>
        </div>

        <div class="professional">
            <h3>Professional Skills</h3>
            <div class="circle">80%<br>Communication</div>
            <div class="circle">75%<br>Problem Solving</div>
            <div class="circle">85%<br>Teamwork</div>
        </div>
    </div>
</section>

<!-- PROJECTS -->
<section class="projects reveal" id="projects">
    <h2 class="section-title">My <span>Projects</span></h2>
    <div class="project-container">
        <div class="project-card">spelling checker using NLP</div>
        <div class="project-card">multilingual chat-bot</div>
        <div class="project-card">FakeNews detection using machine learning</div>
    </div>
</section>

<!-- CONTACT -->
<section class="contact reveal" id="contact">
    <h2 class="section-title">Contact <span>Me</span></h2>
    <form>
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <textarea placeholder="Your Message"></textarea>
        <button type="submit">Submit</button>
    </form>
</section>

<script src="script.js"></script>
</body>
</html>





#css code



* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: linear-gradient(135deg, #020c14, #061b2d);
    color: #fff;
}

header {
    padding: 20px 10%;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    color: #00f7ff;
}

.nav-links {
    list-style: none;
    display: flex;
}

.nav-links li {
    margin-left: 20px;
}

.nav-links a {
    color: white;
    text-decoration: none;
}

.home {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 80px 10%;
}

.home-content h1 {
    font-size: 45px;
}

.typing {
    color: #00f7ff;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 10px 25px;
    background: #00f7ff;
    color: black;
    border-radius: 30px;
    text-decoration: none;
}

.glow-circle {
    width: 280px;
    height: 280px;
    border-radius: 50%;
    padding: 8px;
    background: linear-gradient(45deg, #00f7ff, #7f00ff);
    animation: glow 2s infinite alternate;
}

.glow-circle img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
}

@keyframes glow {
    from { box-shadow: 0 0 20px #00f7ff; }
    to { box-shadow: 0 0 40px #7f00ff; }
}

.section-title {
    text-align: center;
    font-size: 40px;
    margin: 60px 0;
}

.section-title span {
    color: #00f7ff;
}

.services-container,
.project-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 0 10%;
}

.service-box,
.project-card {
    background: #061b2d;
    padding: 25px;
    border-radius: 15px;
    box-shadow: 0 0 20px #00f7ff33;
    text-align: center;
}

.skills-container {
    display: flex;
    justify-content: space-around;
    padding: 0 10%;
}

.skill {
    margin: 10px 0;
}

.bar {
    height: 8px;
    background: #00f7ff;
    border-radius: 10px;
}

.html { width: 90%; }
.css { width: 85%; }
.js { width: 75%; }
.py { width: 70%; }

.circle {
    margin: 15px;
    padding: 30px;
    border: 3px solid #00f7ff;
    border-radius: 50%;
    text-align: center;
}

.contact form {
    padding: 0 30%;
    display: flex;
    flex-direction: column;
}

.contact input,
.contact textarea {
    margin: 10px 0;
    padding: 10px;
}

.contact button {
    background: #00f7ff;
    padding: 10px;
    border: none;
}

.reveal {
    opacity: 0;
    transform: translateY(50px);
    transition: 0.8s;
}

.reveal.active {
    opacity: 1;
    transform: translateY(0);
}

@media (max-width: 900px) {
    .home {
        flex-direction: column;
        text-align: center;
    }
}


#javascript code
const texts = ["Full Stack Developer", "python developer", "UI/UX Designer"];
let count = 0, index = 0;

function type() {
    if (count === texts.length) count = 0;
    let current = texts[count];
    document.querySelector(".typing").textContent = current.slice(0, ++index);
    if (index === current.length) {
        count++;
        index = 0;
        setTimeout(type, 1000);
    } else {
        setTimeout(type, 100);
    }
}
type();

// Scroll reveal
window.addEventListener("scroll", () => {
    document.querySelectorAll(".reveal").forEach(el => {
        if (el.getBoundingClientRect().top < window.innerHeight - 100) {
            el.classList.add("active");
        }
    });
});











