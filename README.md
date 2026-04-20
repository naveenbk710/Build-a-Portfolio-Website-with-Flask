# Build-a-Portfolio-Website-with-Flask
from flask import Flask, request, redirect, url_for, render_template_string

app = Flask(__name__)


template = """
<!DOCTYPE html>
<html>
<head>
    <title>My Portfolio</title>
    <style>
        body {
            font-family: Arial;
            margin: 0;
            text-align: center;
            background: #f4f4f4;
        }
        header {
            background: #333;
            color: white;
            padding: 15px;
        }
        nav a {
            margin: 10px;
            color: white;
            text-decoration: none;
        }
        section {
            padding: 20px;
        }
        form input, textarea {
            width: 250px;
            padding: 8px;
            margin: 5px;
        }
        button {
            padding: 10px 20px;
            background: #333;
            color: white;
            border: none;
        }
    </style>
</head>
<body>

<header>
    <h1>My Portfolio</h1>
    <nav>
        <a href="/">Home</a>
        <a href="/contact">Contact</a>
    </nav>
</header>

{% if page == 'home' %}
<section>
    <h2>About Me</h2>
    <p>Hello! I'm a Python developer learning Flask.</p>
</section>

<section>
    <h2>Projects</h2>
    <ul>
        <li>REST API with Flask</li>
        <li>Data Analysis using Pandas</li>
        <li>Web Scraper</li>
    </ul>
</section>
{% endif %}

{% if page == 'contact' %}
<h1>Contact Me</h1>
<form method="POST">
    <input type="text" name="name" placeholder="Your Name" required><br>
    <input type="email" name="email" placeholder="Your Email" required><br>
    <textarea name="message" placeholder="Your Message" required></textarea><br>
    <button type="submit">Send</button>
</form>
{% endif %}

<footer>
    <p>© 2026 My Portfolio</p>
</footer>

</body>
</html>
"""

@app.route('/')
def home():
    return render_template_string(template, page='home')

@app.route('/contact', methods=['GET', 'POST'])
def contact():
    if request.method == 'POST':
        name = request.form['name']
        email = request.form['email']
        message = request.form['message']

        print("Name:", name)
        print("Email:", email)
        print("Message:", message)

        return redirect(url_for('home'))

    return render_template_string(template, page='contact')

if __name__ == '__main__':
    app.run(debug=True)
