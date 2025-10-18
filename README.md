<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SafeStore Security</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #F9FAFB;
      color: #1E3A8A;
    }
    header {
      background-color: #1E3A8A;
      color: white;
      padding: 1rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    nav a {
      color: white;
      margin: 0 1rem;
      text-decoration: none;
    }
    .logo {
      font-weight: bold;
      font-size: 1.5rem;
    }
    .section {
      padding: 2rem;
      max-width: 800px;
      margin: auto;
    }
    .btn {
      background-color: #3B82F6;
      color: white;
      padding: 0.5rem 1rem;
      border: none;
      cursor: pointer;
    }
    form input, form textarea {
      width: 100%;
      padding: 0.5rem;
      margin: 0.5rem 0;
      border: 1px solid #6B7280;
      border-radius: 4px;
    }
    footer {
      background-color: #6B7280;
      color: white;
      text-align: center;
      padding: 1rem;
    }
    @media (max-width: 600px) {
      nav {
        display: flex;
        flex-direction: column;
      }
      nav a {
        margin: 0.5rem 0;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">SafeStore Security</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="home" class="section">
    <h1>Welcome to SafeStore Security</h1>
    <p>Your trusted partner in securing what matters most. We offer reliable, cutting-edge security solutions tailored to your needs.</p>
  </section>

  <section id="about" class="section">
    <h2>About Us</h2>
    <p>SafeStore Security is a locally owned business committed to protecting homes and businesses with advanced security systems and exceptional service.</p>
  </section>

  <section id="services" class="section">
    <h2>Our Services</h2>
    <ul>
      <li>Home Security Systems</li>
      <li>Commercial Surveillance</li>
      <li>24/7 Monitoring</li>
      <li>Smart Access Control</li>
    </ul>
  </section>

  <section id="contact" class="section">
    <h2>Request a Quote</h2>
    <form>
      <input type="text" name="name" placeholder="Your Name" required />
      <input type="email" name="email" placeholder="Your Email" required />
      <textarea name="message" rows="5" placeholder="Tell us what you need..." required></textarea>
      <button type="submit" class="btn">Submit</button>
    </form>
  </section>

  <footer>
    &copy; 2025 SafeStore Security. All rights reserved.
  </footer>

</body>
</html>
