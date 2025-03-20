<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WEB PORTOFOLIO</title>
    <link rel="icon" href="view.jpg" type="image/jpg">
    <link rel="stylesheet" href="style.css">
</head>
<body>
   
    
    html {
        scroll-behavior: smooth;
    }</style>
    <header>
        <div class="main-container">
            <div class="nav">
                <div class="logo">
                    <a href="">WEB PROFILE</a>
                </div>
                <nav>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#skills">Skills</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </nav>
            </div>
            <section id="home">
                <div class="home-left">
                    <h3>Hello everyone! My name is</h3>
                    <h1 class="home-name">JULIAN OMAR</h1>
                    <p>I am a student at MAN IC Batam</p>
                    <br>
                    <a href="#sosmed">
                        <button class="btn">Click me!</button>
                    </a>
                </div>
                <div class="home-right">
                    <img src="WhatsApp Image 2024-04-24 at 07.31.37.jpeg" alt="profile-picture">
                </div>
            </section>
        </div>
    </header>
    <section id="about">
        <div class="main-container">
            <h2 class="section-title-about">About Me</h2>
            <p style="text-align:center;">I love reading and writing</p>
            <br>
            <div class="grid-3">
                <div class="about">
                    <div class="about-icon">
                        <img src="headset.jpeg" alt="HTML">
                        <h4>Listening music</h4>
                        <p>I love listening pop music </p>
                    </div>
                </div>
                <div class="about">
                    <div class="about-icon">
                        <img src="eating.jpg" alt="CSS">
                        <h4>Eating</h4>
                        <p>I like eating chocolate,cake adn something crispy</p>
                    </div>
                </div>
                <div class="about">
                    <div class="about-icon">
                        <img src="reading.webp" alt="JavaScript">
                        <h4>Reading</h4>
                        <p>i like reading education book and article in internet</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
    <section class="skills" id="skills">
        <div class="section-heading text-center">
            <h2>Skills</h2>
        </div>
                </div>
                <div class="barWrapper">
                    <span class="progressText">Dicipline</span>
                    <div class="progress">
                        <div class="progress-bar css" style="width:85%"></div>
                    </div>
                    <h3>90%</h3>
                </div>
                <div class="barWrapper">
                    <span class="progressText">Good listening</span>
                    <div class="progress">
                        <div class="progress-bar js" style="width:75%"></div>
                    </div>
                    <h3>85%</h3>
                </div>
            </div>
        </div>
    </section>
    <section class="contact" id="contact">
        <div class="section-heading text-center">
            <h2>Let's Connect!</h2>
        </div>
        <div class="container">
            <form id="contactform">
                <div class="form-group">
                    <label for="name">Name:</label>
                    <input type="text" id="name" name="name" required>
                </div>
                <div class="form-group">
                    <label for="email">Email:</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div class="form-group">
                    <label for="message">Message:</label>
                    <textarea id="message" name="message" required></textarea>
                    <button type="submit">Send!</button>
                </div>
            </form>
        </div>
    </section>
    <footer>
        <div class="footer-container">
            <div class="footer-icon">
                <a href="#sosmed1">
                    <img src="image.png" alt="Instagram" height="24" width="24">
                </a>
                <a href="#sosmed2">
                    <img src="github.jpg" alt="GitHub" height="24" width="24">
                </a>
                <a href="#sosmed3">
                    <img src="youtube.png" alt="YouTube" height="24" width="24">
                </a>
            </div>
            <p>&#169; 2025 Julian Omar. All rights reserved.</p>
        </div>
    </footer>
</body>
</html>