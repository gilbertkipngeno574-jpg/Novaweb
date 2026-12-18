# Novaweb
index.html
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #f8fafc;
    color: #172033;
    line-height: 1.6;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #101827;
}logo {
    color: white;
    font-size: 27px;
    font-weight: bold;
    text-decoration: none;
}

.logo span {
    color: #38bdf8;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 25px;
}

.nav-links a {
    color: white;
    text-decoration: none;
}

.nav-links a:hover {
    color: #38bdf8;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 25px;
}

.nav-links a {
    color: white;
    text-decoration: none;
}

.nav-links a:hover {
    color: #38bdf8;
}

.hero {
    min-height: 75vh;
    display: flex;
    align-items: center;
    padding: 70px 10%;
    background: linear-gradient(135deg, #101827, #164e78);
    color: white;
}

.hero-content {
    max-width: 650px;
}

.tagline {
    color: #38bdf8;
    font-weight: bold;
    letter-spacing: 3px;
}

.hero h1 {
    font-size: clamp(36px, 6vw, 60px);
    line-height: 1.15;
    margin: 20px 0;
}

.hero-content > p {
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    padding: 13px 25px;background: #0ea5e9;
    color: white;
    border-radius: 7px;
    text-decoration: none;
    margin-top: 15px;
}

.btn:hover {
    background: #0284c7;
}

.about, .services, .contact {
    padding: 75px 10%;
    text-align: center;
}

section h2 {
    font-size: 32px;
    margin-bottom: 20px;
}

.about p, .contact p {
    max-width: 700px;
    margin: auto;
}service-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
    margin-top: 35px;
}

.service-card {
    padding: 30px 20px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 5px 20px rgba(0,0,0,0.07);
}

.service-card h3 {
    color: #0284c7;
    margin-bottom: 12px;
}

.contact {
    background: #eaf5fc;
}

footer {
    background: #101827;
    color: white;
    text-align: center;
    padding: 25px;
}

@media (max-width: 600px) {
    .navbar {
        flex-direction: column;
        gap: 15px;
    }

    .nav-links {
        gap: 12px;
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero {
        padding: 65px 7%;
    }
}
