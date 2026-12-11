<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mallampati Sumanth</title>
<meta name="claude:search" content="Simple profile card for Mallampati Sumanth, an AI engineer and full-stack developer, with a short bio, key stats, and contact links.">
<style>
  :root {
    --bg: #f5f7f8;
    --card: #ffffff;
    --text: #111827;
    --muted: #6b7280;
    --accent: #2D9C7C;
    --accent2: #0077B5;
    --border: #e5e7eb;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #0d1117;
      --card: #161b22;
      --text: #e6edf3;
      --muted: #8b949e;
      --border: #30363d;
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"] {
    --bg: #0d1117;
    --card: #161b22;
    --text: #e6edf3;
    --muted: #8b949e;
    --border: #30363d;
    color-scheme: dark;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Inter, Roboto, sans-serif;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
  }
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    width: 100%;
    max-width: 440px;
    overflow: hidden;
    box-shadow: 0 10px 30px rgba(0,0,0,0.08);
  }
  .banner {
    height: 110px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
  }
  .content {
    padding: 0 28px 28px;
    text-align: center;
    margin-top: -48px;
  }
  .avatar {
    width: 96px; height: 96px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #fff;
    font-size: 32px;
    font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    margin: 0 auto;
    border: 4px solid var(--card);
  }
  h1 { font-size: 24px; margin-top: 14px; }
  .role { color: var(--accent); font-weight: 600; font-size: 15px; margin-top: 4px; }
  .status {
    display: inline-block;
    margin-top: 12px;
    font-size: 13px;
    padding: 5px 12px;
    border-radius: 999px;
    background: rgba(45,156,124,0.12);
    color: var(--accent);
    font-weight: 600;
  }
  .bio {
    color: var(--muted);
    font-size: 15px;
    line-height: 1.6;
    margin: 18px 0 22px;
  }
  .stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin-bottom: 22px;
  }
  .stat {
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 12px 6px;
  }
  .stat strong { display: block; font-size: 18px; }
  .stat span { font-size: 12px; color: var(--muted); }
  .links {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .links a {
    display: block;
    text-decoration: none;
    color: #fff;
    font-weight: 600;
    padding: 12px;
    border-radius: 12px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    transition: transform .15s ease, opacity .15s ease;
  }
  .links a:hover { transform: translateY(-2px); opacity: .92; }
  .links a.secondary {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
  }
  @media (max-width: 480px) {
    .stats { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>
  <main class="card">
    <div class="banner"></div>
    <div class="content">
      <div class="avatar">MS</div>
      <h1>Mallampati Sumanth</h1>
      <p class="role">AI Engineer &amp; Full-Stack Developer</p>
      <span class="status">Open to work</span>

      <p class="bio">
        I build end-to-end AI systems, from data and models to deployment.
        Focused on machine learning, generative AI, and scalable backend systems.
      </p>

      <div class="stats">
        <div class="stat"><strong>2,200+</strong><span>Platform users</span></div>
        <div class="stat"><strong>400K+</strong><span>Impressions</span></div>
        <div class="stat"><strong>Top 5</strong><span>Smart India Hackathon</span></div>
      </div>

      <div class="links">
        <a href="mailto:2300040361eceelge@gmail.com">Email me</a>
        <a href="https://linkedin.com/in/sumanth-mallampati" class="secondary">LinkedIn</a>
        <a href="https://github.com/mallampati-sumanth" class="secondary">GitHub</a>
      </div>
    </div>
  </main>
</body>
</html>
