# solveit
it 
.animated-word {
    font-size: 36px; /* Adjust font size as needed */
    animation: slide 2s ease-in-out infinite; /* Adjust duration and timing function as needed */
}

@keyframes slide {
    0% {
        transform: translateY(-100%);
        opacity: 0;
    }
    50% {
        transform: translateY(0);
        opacity: 1;
    }
    100% {
        transform: translateY(100%);
        opacity: 0;
    }
}

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Animated Word</title>
<link rel="stylesheet" href="animation.css"> <!-- Link your CSS file -->
</head>
<body>

<div class="animated-word">Animation</div>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SolveIT - Find Freelancers & Jobs</title>
    <link rel="stylesheet" href="style.css">
    <link rel="icon" type="image/png" href="Logo.jpeg">
</head>
<body>

    <!-- Animated Background Video Section -->
    <div class="background-video">
        <video autoplay muted loop>
            <source src="MAINVIDEO.MP4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
        <div class="overlay"></div>
        <div class="content">

            <!-- Navigation Bar 
            <header>
                <nav>
                    <div class="logo"><a href="#">SOLVE-IT</a></div>
                    <ul class="nav-links">
                        <li><a href="2ndpage.html" class="home-button">Home</a></li>
                        <li><a href="browse_jobs/index.html" class="browse-jobs-button">Browse Jobs</a></li>
                        <li><a href="#" class="post-a-job-button">Post a Job</a></li>
                        <li><a href="Service_page.html" class="service-button">Services</a></li>
                        <li><a href="login/index.html" class="log-in-button">Log In</a></li>
                    </ul>
                </nav>
            </header> -->

            <!-- Hero Section with Animated Words -->
            <section class="hero">
                <h1 class="animated-text">Welcome to <span class="highlight">SolveIT</span> - <br> Where Freelancers Meet Opportunity</h1>
                <p>Join thousands of freelancers and businesses connecting on our platform.</p>
                <a href="2nd page home/2ndpagehome.html" class="btn">Get Started</a>
            </section>
        </div>
    </div>

    <!-- Footer Section -->
    <footer>
        <p>&copy; 2024 SolveIT. Designed by Sahabuddin | <a href="privacy.html">Privacy Policy</a> | <a href="terms.html">Terms of Service</a></p>
    </footer>

</body>
</html>

/* Reset and global styling */
body, h1, h2, h3, p, ul, li {
    margin: 0;
    padding: 0;
    text-decoration: none;
    list-style: none;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background: linear-gradient(to right, #4b6cb7, #254687); /* Initial gradient */
    overflow: hidden;
    color: #f5f5f5;
}

/* Background Video with overlay */
.background-video {
    position: absolute;
    top: 0;
    left: 0;
    z-index: -1;
    width: 100%;
    height: 100%;
    overflow: hidden;
}

video {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.4); /* Semi-transparent overlay */
}

.content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    color: #f0f0f0;
    text-align: center;
    z-index: 1;
}

/* Navigation Styling */
nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 10px 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo a {
    color: #ffffff;
    font-size: 28px;
    font-weight: bold;
    text-transform: uppercase;
    text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
}

.nav-links {
    display: flex;
    gap: 15px;
}

.nav-links a {
    color: #ffffff;
    padding: 10px 20px;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
    text-transform: uppercase;
    border-radius: 5px;
    transition: background-color 0.3s ease;
}

.nav-links a:hover {
    background: rgba(0, 0, 0, 0.5); /* Darken on hover */
}

/* Hero Section with Animated Text */
.hero h1 {
    font-size: 3.5rem;
    color: #e0e0e0;
    text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8);
    margin-bottom: 20px;
    animation: fadeIn 3s ease forwards;
}

.hero p {
    font-size: 1.5rem;
    color: #d8d8d8;
    margin-bottom: 30px;
    animation: fadeIn 4s ease forwards;
}

.btn {
    display: inline-block;
    padding: 15px 30px;
    background-color: #007bff;
    color: #fff;
    text-decoration: none;
    border-radius: 10px;
    transition: background-color 0.3s ease;
}

.btn:hover {
    background-color: #08e5bc;
}

/* Animated Background Gradient */
@keyframes gradientBackground {
    0% { background-color: #4b6cb7; }
    50% { background-color: #254687; }
    100% { background-color: #4b6cb7; }
}

body {
    animation: gradientBackground 10s infinite alternate;
}

/* Animated Text with Fade Effect */
@keyframes fadeIn {
    from { opacity: 0; transform: translateY(-20px); }
    to { opacity: 1; transform: translateY(0); }
}

.animated-text {
    display: inline-block;
    overflow: hidden;
    white-space: nowrap;
    border-right: 3px solid #f0f0f0;
    animation: typing 4s steps(30) infinite, blink 0.75s step-end infinite alternate;
}

.highlight {
    color: #08e5bc;
    font-weight: bold;
}

/* Typing and Blinking Cursor Animations */
@keyframes typing {
    from { width: 0; }
    to { width: 100%; }
}

@keyframes blink {
    50% { border-color: transparent; }
}

/* Footer Styling */
footer {
    background-color: #171717;
    color: #ffffff;
    text-align: center;
    padding: 10px 0;
    font-size: 14px;
}

footer a {
    color: #ffffff;
    text-decoration: none;
}

footer a:hover {
    text-decoration: underline;
}

/* Button Color Customizations */
.home-button, .browse-jobs-button, .post-a-job-button, .service-button, .log-in-button {
    padding: 10px 20px;
    border-radius: 5px;
    transition: background-color 0.3s ease;
}

.home-button {
    background-color: #4CAF50; /* Green */
}

.home-button:hover {
    background-color: #379838; /* Darker green */
}

.browse-jobs-button, .post-a-job-button, .service-button, .log-in-button {
    background-color: #45a049; /* Blue */
}

.browse-jobs-button:hover, .post-a-job-button:hover, .service-button:hover, .log-in-button:hover {
    background-color: #0056b3; /* Darker blue */
}
