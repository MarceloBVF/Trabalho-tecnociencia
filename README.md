<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sensor LDS — Guia Completo sobre LiDAR Rotativo</title>
<meta name="description" content="Tudo sobre o Sensor LDS: princípio de funcionamento, especificações técnicas, aplicações em robótica e SLAM.">
<style>
  :root {
    --bg: #0a0e1a;
    --bg-2: #111827;
    --card: #161d2e;
    --primary: #00d4ff;
    --primary-2: #0077ff;
    --accent: #ff3d7f;
    --text: #e6edf3;
    --text-dim: #9aa5b1;
    --border: #1f2937;
    --grad: linear-gradient(135deg, #00d4ff 0%, #0077ff 100%);
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.7;
    overflow-x: hidden;
  }

  /* HEADER */
  header {
    position: fixed; top: 0; left: 0; right: 0;
    background: rgba(10, 14, 26, 0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    z-index: 100;
    padding: 1rem 2rem;
  }
  nav {
    max-width: 1200px; margin: 0 auto;
    display: flex; justify-content: space-between; align-items: center;
  }
  .logo {
    font-weight: 700; font-size: 1.3rem;
    background: var(--grad);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .logo span { color: var(--text); -webkit-text-fill-color: var(--text); }
  .nav-links { display: flex; gap: 2rem; list-style: none; }
  .nav-links a {
    color: var(--text-dim); text-decoration: none;
    font-size: 0.95rem; transition: color 0.3s;
    position: relative;
  }
  .nav-links a:hover { color: var(--primary); }
  .nav-links a::after {
    content: ''; position: absolute; bottom: -4px; left: 0;
    width: 0; height: 2px; background: var(--primary);
    transition: width 0.3s;
  }
  .nav-links a:hover::after { width: 100%; }
  .menu-toggle { display: none; background: none; border: none; color: var(--text); font-size: 1.5rem; cursor: pointer; }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    position: relative; overflow: hidden;
    padding: 6rem 2rem 4rem;
    background:
      radial-gradient(circle at 20% 30%, rgba(0, 212, 255, 0.15), transparent 50%),
      radial-gradient(circle at 80% 70%, rgba(0, 119, 255, 0.15), transparent 50%),
      var(--bg);
  }
  .hero-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(0, 212, 255, 0.05) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0, 212, 255, 0.05) 1px, transparent 1px);
    background-size: 50px 50px;
    mask-image: radial-gradient(ellipse at center, black 30%, transparent 70%);
  }
  .hero-content {
    max-width: 900px; text-align: center;
    position: relative; z-index: 2;
    animation: fadeUp 1s ease;
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .badge {
    display: inline-block;
    padding: 0.4rem 1rem;
    background: rgba(0, 212, 255, 0.1);
    border: 1px solid rgba(0, 212, 255, 0.3);
    border-radius: 50px;
    font-size: 0.85rem;
    color: var(--primary);
    margin-bottom: 1.5rem;
    letter-spacing: 1px;
  }
  .hero h1 {
    font-size: clamp(2.2rem, 5vw, 4rem);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 1.5rem;
    letter-spacing: -1px;
  }
  .hero h1 .highlight {
    background: var(--grad);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .hero p {
    font-size: 1.15rem;
    color: var(--text-dim);
    max-width: 700px;
    margin: 0 auto 2.5rem;
  }
  .hero-buttons { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }
  .btn {
    padding: 0.9rem 2rem;
    border-radius: 8px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s;
    display: inline-flex; align-items: center; gap: 0.5rem;
    border: none; cursor: pointer;
    font-size: 1rem;
  }
  .btn-primary {
    background: var(--grad);
    color: white;
    box-shadow: 0 4px 20px rgba(0, 212, 255, 0.3);
  }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 30px rgba(0, 212, 255, 0.5); }
  .btn-secondary {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
  }
  .btn-secondary:hover { border-color: var(--primary); color: var(--primary); }

  /* SECTIONS */
  section { padding: 5rem 2rem; position: relative; }
  .container { max-width: 1200px; margin: 0 auto; }
  .section-header { text-align: center; margin-bottom: 3.5rem; }
  .section-tag {
    color: var(--primary);
    font-size: 0.9rem;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 0.8rem;
    display: block;
  }
  .section-title {
    font-size: clamp(1.8rem, 3.5vw, 2.8rem);
    font-weight: 700;
    margin-bottom: 1rem;
    letter-spacing: -0.5px;
  }
  .section-subtitle {
    color: var(--text-dim);
    max-width: 700px;
    margin: 0 auto;
    font-size: 1.05rem;
  }

  /* O QUE É */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: center;
  }
  .about-text p { margin-bottom: 1rem; color: var(--text-dim); }
  .about-text strong { color: var(--text); }
  .about-visual {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 2rem;
    position: relative;
    overflow: hidden;
  }
  .lidar-demo {
    width: 100%; aspect-ratio: 1;
    position: relative;
    display: flex; align-items: center; justify-content: center;
  }
  .lidar-center {
    width: 60px; height: 60px;
    background: var(--grad);
    border-radius: 50%;
    box-shadow: 0 0 40px rgba(0, 212, 255, 0.6);
    z-index: 3;
    display: flex; align-items: center; justify-content: center;
    color: white; font-weight: bold;
  }
  .lidar-ring {
    position: absolute;
    border: 2px solid rgba(0, 212, 255, 0.3);
    border-radius: 50%;
    animation: pulse 3s infinite;
  }
  .lidar-ring:nth-child(2) { width: 40%; height: 40%; animation-delay: 0s; }
  .lidar-ring:nth-child(3) { width: 65%; height: 65%; animation-delay: 0.5s; }
  .lidar-ring:nth-child(4) { width: 90%; height: 90%; animation-delay: 1s; }
  @keyframes pulse {
    0% { transform: scale(0.8); opacity: 1; border-color: rgba(0, 212, 255, 0.8); }
    100% { transform: scale(1.2); opacity: 0; border-color: rgba(0, 212, 255, 0); }
  }
  .lidar-beam {
    position: absolute;
    top: 50%; left: 50%;
    width: 50%; height: 2px;
    background: linear-gradient(90deg, var(--primary), transparent);
    transform-origin: left center;
    animation: rotate 4s linear infinite;
    box-shadow: 0 0 10px var(--primary);
  }
  @keyframes rotate {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
  }

  /* FUNCIONAMENTO */
  .how-it-works { background: var(--bg-2); }
  .steps {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1.5rem;
  }
  .step {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 2rem;
    position: relative;
    transition: all 0.3s;
  }
  .step:hover {
    transform: translateY(-5px);
    border-color: var(--primary);
    box-shadow: 0 10px 30px rgba(0, 212, 255, 0.15);
  }
  .step-number {
    position: absolute; top: -15px; left: 20px;
    width: 40px; height: 40px;
    background: var(--grad);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-weight: 700;
    color: white;
    box-shadow: 0 4px 15px rgba(0, 212, 255, 0.4);
  }
  .step h3 { margin: 1rem 0 0.8rem; font-size: 1.15rem; }
  .step p { color: var(--text-dim); font-size: 0.95rem; }

  /* SPECS */
  .specs-table {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    max-width: 800px;
    margin: 0 auto;
  }
  .specs-table table { width: 100%; border-collapse: collapse; }
  .specs-table th, .specs-table td {
    padding: 1.1rem 1.5rem;
    text-align: left;
    border-bottom: 1px solid var(--border);
  }
  .specs-table th {
    background: rgba(0, 212, 255, 0.08);
    color: var(--primary);
    font-weight: 600;
    font-size: 0.9rem;
    letter-spacing: 1px;
    text-transform: uppercase;
  }
  .specs-table tr:last-child td { border-bottom: none; }
  .specs-table tr:hover { background: rgba(0, 212, 255, 0.03); }
  .specs-table td:first-child { font-weight: 600; color: var(--text); }
  .specs-table td:last-child { color: var(--text-dim); }

  /* APLICAÇÕES */
  .applications { background: var(--bg-2); }
  .app-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
  }
  .app-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 2rem;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  .app-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: var(--grad);
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }
  .app-card:hover::before { transform: scaleX(1); }
  .app-card:hover { transform: translateY(-5px); border-color: var(--primary); }
  .app-icon {
    width: 50px; height: 50px;
    background: rgba(0, 212, 255, 0.1);
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1.2rem;
    font-size: 1.5rem;
  }
  .app-card h3 { margin-bottom: 0.8rem; font-size: 1.2rem; }
  .app-card p { color: var(--text-dim); font-size: 0.95rem; }

  /* COMPARAÇÃO */
  .comparison {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 1.5rem;
  }
  .compare-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 2rem;
  }
  .compare-card.featured {
    border-color: var(--primary);
    background: linear-gradient(135deg, rgba(0, 212, 255, 0.08), rgba(0, 119, 255, 0.05));
  }
  .compare-card h3 {
    font-size: 1.3rem;
    margin-bottom: 1rem;
    display: flex; align-items: center; gap: 0.5rem;
  }
  .compare-card.featured h3 { color: var(--primary); }
  .compare-list { list-style: none; }
  .compare-list li {
    padding: 0.6rem 0;
    color: var(--text-dim);
    display: flex; align-items: flex-start; gap: 0.6rem;
    border-bottom: 1px dashed var(--border);
    font-size: 0.95rem;
  }
  .compare-list li:last-child { border-bottom: none; }
  .compare-list .icon { color: var(--primary); flex-shrink: 0; }

  /* FAQ */
  .faq { background: var(--bg-2); }
  .faq-list { max-width: 800px; margin: 0 auto; }
  .faq-item {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    margin-bottom: 1rem;
    overflow: hidden;
    transition: border-color 0.3s;
  }
  .faq-item.active { border-color: var(--primary); }
  .faq-question {
    padding: 1.3rem 1.5rem;
    cursor: pointer;
    display: flex; justify-content: space-between; align-items: center;
    font-weight: 600;
    user-select: none;
  }
  .faq-question:hover { color: var(--primary); }
  .faq-toggle {
    font-size: 1.5rem;
    color: var(--primary);
    transition: transform 0.3s;
  }
  .faq-item.active .faq-toggle { transform: rotate(45deg); }
  .faq-answer {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.4s ease, padding 0.4s ease;
    padding: 0 1.5rem;
    color: var(--text-dim);
  }
  .faq-item.active .faq-answer {
    max-height: 300px;
    padding: 0 1.5rem 1.3rem;
  }

  /* FOOTER */
  footer {
    background: var(--bg);
    border-top: 1px solid var(--border);
    padding: 3rem 2rem 2rem;
    text-align: center;
  }
  .footer-content { max-width: 1200px; margin: 0 auto; }
  .footer-logo {
    font-size: 1.5rem; font-weight: 700;
    background: var(--grad);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 1rem;
  }
  .footer-text { color: var(--text-dim); margin-bottom: 1.5rem; font-size: 0.95rem; }
  .footer-links {
    display: flex; gap: 2rem; justify-content: center;
    flex-wrap: wrap; margin-bottom: 2rem;
  }
  .footer-links a { color: var(--text-dim); text-decoration: none; transition: color 0.3s; }
  .footer-links a:hover { color: var(--primary); }
  .copyright {
    padding-top: 1.5rem;
    border-top: 1px solid var(--border);
    color: var(--text-dim);
    font-size: 0.85rem;
  }

  /* RESPONSIVO */
  @media (max-width: 768px) {
    .nav-links { display: none; position: absolute; top: 100%; left: 0; right: 0; background: var(--bg-2); flex-direction: column; padding: 1.5rem; gap: 1rem; border-bottom: 1px solid var(--border); }
    .nav-links.active { display: flex; }
    .menu-toggle { display: block; }
    .about-grid { grid-template-columns: 1fr; }
    section { padding: 3.5rem 1.5rem; }
    .hero { padding: 5rem 1.5rem 3rem; }
  }
</style>
</head>
<body>

<header>
  <nav>
    <div class="logo">LDS<span>.Tech</span></div>
    <ul class="nav-links" id="navLinks">
      <li><a href="#sobre">O que é</a></li>
      <li><a href="#funcionamento">Funcionamento</a></li>
      <li><a href="#specs">Especificações</a></li>
      <li><a href="#aplicacoes">Aplicações</a></li>
      <li><a href="#comparacao">Comparação</a></li>
      <li><a href="#faq">FAQ</a></li>
    </ul>
    <button class="menu-toggle" onclick="document.getElementById('navLinks').classList.toggle('active')">☰</button>
  </nav>
</header>

<!-- HERO -->
<section class="hero">
  <div class="hero-grid"></div>
  <div class="hero-content">
    <span class="badge">⚡ TECNOLOGIA DE PRECISÃO</span>
    <h1>Sensor <span class="highlight">LDS</span>: A Revolução do Mapeamento a Laser</h1>
    <p>Descubra como o <em>Laser Distance Sensor</em> transformou a robótica moderna, permitindo que máquinas "enxerguem" o mundo em 360° com precisão milimétrica.</p>
    <div class="hero-buttons">
      <a href="#sobre" class="btn btn-primary">Começar a explorar →</a>
      <a href="#specs" class="btn btn-secondary">Ver especificações</a>
    </div>
  </div>
</section>

<!-- O QUE É -->
<section id="sobre">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Introdução</span>
      <h2 class="section-title">O que é o Sensor LDS?</h2>
      <p class="section-subtitle">Um LiDAR rotativo compacto que permite o mapeamento em tempo real do ambiente ao redor</p>
    </div>
    <div class="about-grid">
      <div class="about-text">
        <p>O <strong>LDS (Laser Distance Sensor)</strong> é um tipo de sensor LiDAR (<em>Light Detection and Ranging</em>) que utiliza um feixe de laser para medir distâncias com altíssima precisão. Diferente dos LiDARs automotivos tradicionais, o LDS é compacto, rotativo e projetado para ambientes internos.</p>
        <p>O modelo mais conhecido é o <strong>LDS-01RR</strong>, desenvolvido pela Xiaomi em parceria com a Slamtec, utilizado em aspiradores robô como o Mi Robot Vacuum. Ele gira a 360° capturando milhares de pontos por segundo, criando um mapa detalhado do ambiente.</p>
        <p>A tecnologia baseia-se no princípio <strong>ToF (Time of Flight)</strong>: o sensor emite pulsos de laser infravermelho e calcula o tempo que a luz leva para retornar após atingir um obstáculo. Com essa informação, é possível determinar a distância exata com precisão de ±1mm.</p>
        <p>Essa capacidade de mapeamento em tempo real é o que permite aos robôs executar algoritmos avançados de <strong>SLAM</strong> (<em>Simultaneous Localization and Mapping</em>), navegando de forma autônoma e inteligente.</p>
      </div>
      <div class="about-visual">
        <div class="lidar-demo">
          <div class="lidar-ring"></div>
          <div class="lidar-ring"></div>
          <div class="lidar-ring"></div>
          <div class="lidar-beam"></div>
          <div class="lidar-center">LDS</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FUNCIONAMENTO -->
<section id="funcionamento" class="how-it-works">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Princípio de funcionamento</span>
      <h2 class="section-title">Como o LDS funciona?</h2>
      <p class="section-subtitle">Entenda o processo de medição por tempo de voo (ToF) em 4 etapas</p>
    </div>
    <div class="steps">
      <div class="step">
        <div class="step-number">1</div>
        <h3>Emissão do Laser</h3>
        <p>Um diodo emite pulsos de laser infravermelho (comprimento de onda ~785nm) em direção ao ambiente. O feixe é invisível ao olho humano, mas seguro (Classe 1).</p>
      </div>
      <div class="step">
        <div class="step-number">2</div>
        <h3>Reflexão no Obstáculo</h3>
        <p>O laser atinge um objeto (parede, móvel, pessoa) e é refletido de volta em direção ao sensor. Superfícies escuras ou muito reflexivas podem reduzir a eficiência.</p>
      </div>
      <div class="step">
        <div class="step-number">3</div>
        <h3>Captura do Retorno</h3>
        <p>Um fotodetector sensível (fotodiodo ou SPAD) capta o laser refletido. Um cronômetro de altíssima precisão mede o tempo exato entre emissão e recepção.</p>
      </div>
      <div class="step">
        <div class="step-number">4</div>
        <h3>Cálculo da Distância</h3>
        <p>A distância é calculada pela fórmula <strong>d = (c × t) / 2</strong>, onde <em>c</em> é a velocidade da luz e <em>t</em> o tempo medido. A rotação contínua gera um mapa 2D completo.</p>
      </div>
    </div>
  </div>
</section>

<!-- ESPECIFICAÇÕES -->
<section id="specs">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Dados técnicos</span>
      <h2 class="section-title">Especificações do LDS-01RR</h2>
      <p class="section-subtitle">Principais características do sensor mais utilizado em robótica doméstica</p>
    </div>
    <div class="specs-table">
      <table>
        <thead>
          <tr>
            <th>Parâmetro</th>
            <th>Valor</th>
          </tr>
        </thead>
        <tbody>
          <tr><td>Alcance de medição</td><td>0,15 m a 12 m (até 6m recomendado)</td></tr>
          <tr><td>Precisão</td><td>± 1% (típico) / ± 2% (máximo)</td></tr>
          <tr><td>Frequência de varredura</td><td>5,5 Hz (rotação completa)</td></tr>
          <tr><td>Pontos por segundo</td><td>~ 2.000 amostras/segundo</td></tr>
          <tr><td>Ângulo de varredura</td><td>360° contínuo</td></tr>
          <tr><td>Resolução angular</td><td>~ 0,36° por ponto</td></tr>
          <tr><td>Comprimento de onda</td><td>785 nm (infravermelho próximo)</td></tr>
          <tr><td>Classe do laser</td><td>Classe 1 (seguro para olhos)</td></tr>
          <tr><td>Alimentação</td><td>5V DC / ~350 mA</td></tr>
          <tr><td>Interface de comunicação</td><td>UART TTL (115200 bps)</td></tr>
          <tr><td>Temperatura de operação</td><td>0°C a 40°C</td></tr>
          <tr><td>Dimensões</td><td>Ø 41 mm × 41,5 mm</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- APLICAÇÕES -->
<section id="aplicacoes" class="applications">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Onde é utilizado</span>
      <h2 class="section-title">Aplicações do Sensor LDS</h2>
      <p class="section-subtitle">Da automação residencial à robótica industrial, as possibilidades são vastas</p>
    </div>
    <div class="app-grid">
      <div class="app-card">
        <div class="app-icon">🤖</div>
        <h3>Aspiradores Robô</h3>
        <p>Aplicação mais popular. Permitem mapeamento eficiente de cômodos, navegação inteligente e limpeza sistemática sem áreas perdidas.</p>
      </div>
      <div class="app-card">
        <div class="app-icon">🚗</div>
        <h3>Veículos Autônomos</h3>
        <p>LiDARs maiores (derivados da mesma tecnologia) são essenciais para carros autônomos, detectando pedestres, outros veículos e obstáculos em 3D.</p>
      </div>
      <div class="app-card">
        <div class="app-icon">🏭</div>
        <h3>Robótica Industrial</h3>
        <p>AGVs (Automated Guided Vehicles) em armazéns e fábricas usam LDS para navegação segura e otimização de rotas logísticas.</p>
      </div>
      <div class="app-card">
        <div class="app-icon">🗺️</div>
        <h3>Drones de Mapeamento</h3>
        <p>Topografia, agricultura de precisão e inspeção de infraestruturas utilizam LiDAR para gerar modelos 3D de alta fidelidade.</p>
      </div>
      <div class="app-card">
        <div class="app-icon">🏗️</div>
        <h3>Construção Civil</h3>
        <p>Medição de ambientes, modelagem BIM e verificação de estruturas com precisão milimétrica, substituindo métodos manuais demorados.</p>
      </div>
      <div class="app-card">
        <div class="app-icon">🎮</div>
        <h3>Realidade Aumentada</h3>
        <p>Dispositivos como iPhone/iPad Pro (LiDAR Scanner) usam a tecnologia para medições rápidas e melhor experiência em apps de AR.</p>
      </div>
    </div>
  </div>
</section>

<!-- COMPARAÇÃO -->
<section id="comparacao">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Análise comparativa</span>
      <h2 class="section-title">LDS vs Outras Tecnologias</h2>
      <p class="section-subtitle">Como o sensor a laser se compara a outras soluções de detecção de distância</p>
    </div>
    <div class="comparison">
      <div class="compare-card">
        <h3>🔊 Ultrassônico</h3>
        <ul class="compare-list">
          <li><span class="icon">▸</span> Alcance curto (até 5m)</li>
          <li><span class="icon">▸</span> Precisão baixa (±1cm)</li>
          <li><span class="icon">▸</span> Sofre com superfícies macias</li>
          <li><span class="icon">▸</span> Muito barato</li>
          <li><span class="icon">▸</span> Ideal para detecção simples</li>
        </ul>
      </div>
      <div class="compare-card featured">
        <h3>⚡ LDS / LiDAR</h3>
        <ul class="compare-list">
          <li><span class="icon">✓</span> Alcance longo (até 12m)</li>
          <li><span class="icon">✓</span> Alta precisão (±1mm)</li>
          <li><span class="icon">✓</span> Varredura 360° em tempo real</li>
          <li><span class="icon">✓</span> Imune a condições de luz</li>
          <li><span class="icon">✓</span> Gera mapas 2D/3D detalhados</li>
        </ul>
      </div>
      <div class="compare-card">
        <h3>📷 Câmeras (Visão)</h3>
        <ul class="compare-list">
          <li><span class="icon">▸</span> Rico em informações visuais</li>
          <li><span class="icon">▸</span> Depende de iluminação</li>
          <li><span class="icon">▸</span> Processamento computacional pesado</li>
          <li><span class="icon">▸</span> Mede distâncias indiretamente</li>
          <li><span class="icon">▸</span> Complementa o LiDAR</li>
        </ul>
      </div>
      <div class="compare-card">
        <h3>🔆 Infravermelho (IR)</h3>
        <ul class="compare-list">
          <li><span class="icon">▸</span> Alcance muito curto (até 1m)</li>
          <li><span class="icon">▸</span> Interferência com luz solar</li>
          <li><span class="icon">▸</span> Baixa precisão em longas distâncias</li>
          <li><span class="icon">▸</span> Custo extremamente baixo</li>
          <li><span class="icon">▸</span> Usado em sensores de proximidade</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- FAQ -->
<section id="faq" class="faq">
  <div class="container">
    <div class="section-header">
      <span class="section-tag">Dúvidas frequentes</span>
      <h2 class="section-title">Perguntas & Respostas</h2>
      <p class="section-subtitle">As questões mais comuns sobre sensores LDS respondidas</p>
    </div>
    <div class="faq-list">
      <div class="faq-item">
        <div class="faq-question">
          <span>O sensor LDS é seguro para os olhos?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>Sim. O LDS opera como <strong>laser Classe 1</strong>, o que significa que é intrinsecamente seguro em todas as condições normais de uso. A potência emitida é muito baixa (da ordem de milivat) e o comprimento de onda (785nm) está fora do espectro visível, não causando danos à retina mesmo em exposição prolongada.</p>
        </div>
      </div>
      <div class="faq-item">
        <div class="faq-question">
          <span>Qual a diferença entre LDS e LiDAR?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>Tecnicamente, o LDS é um <strong>tipo de LiDAR</strong>. O termo "LiDAR" é genérico e abrange qualquer sistema de detecção por laser, incluindo os usados em carros autônomos (que são maiores e mais potentes). "LDS" geralmente se refere aos modelos compactos e rotativos usados em robótica doméstica, como o LDS-01RR da Xiaomi.</p>
        </div>
      </div>
      <div class="faq-item">
        <div class="faq-question">
          <span>O LDS funciona em superfícies escuras ou espelhadas?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>Superfícies <strong>muito escuras</strong> absorvem o laser, reduzindo o sinal de retorno e limitando o alcance. Superfícies <strong>altamente reflexivas</strong> (espelhos, metais polidos) podem desviar o feixe, causando leituras erráticas. Na prática, o LDS funciona bem na maioria dos materiais domésticos (madeira, tecido, paredes pintadas).</p>
        </div>
      </div>
      <div class="faq-item">
        <div class="faq-question">
          <span>Como o robô usa o LDS para navegar (SLAM)?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>O algoritmo <strong>SLAM</strong> (<em>Simultaneous Localization and Mapping</em>) combina as leituras do LDS com dados de odometria (rodas) para construir um mapa do ambiente enquanto estima a posição do robô dentro dele. Técnicas como <em>ICP</em> (Iterative Closest Point) e filtros de Kalman são usadas para alinhar varreduras consecutivas e corrigir erros acumulados.</p>
        </div>
      </div>
      <div class="faq-item">
        <div class="faq-question">
          <span>Posso usar o LDS em projetos Arduino/Raspberry Pi?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>Sim! O LDS-01RR se comunica via <strong>UART TTL</strong> (115200 bps), sendo facilmente integrável com Arduino, ESP32, Raspberry Pi e outros microcontroladores. Existem bibliotecas prontas (como <em>LDS-01RR Arduino Library</em>) e projetos de código aberto que facilitam a leitura dos dados e visualização do mapa em tempo real.</p>
        </div>
      </div>
      <div class="faq-item">
        <div class="faq-question">
          <span>Qual a vida útil do sensor?</span>
          <span class="faq-toggle">+</span>
        </div>
        <div class="faq-answer">
          <p>O LDS possui um motor DC sem escovas (<em>brushless</em>) com vida útil estimada em <strong>mais de 5.000 horas</strong> de operação contínua. Em uso doméstico normal (aspiradores robô), isso equivale a vários anos de uso. A principal causa de falha é acúmulo de poeira no mecanismo rotativo, que pode ser resolvido com limpeza periódica.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-content">
    <div class="footer-logo">LDS.Tech</div>
    <p class="footer-text">Conteúdo educativo sobre sensores LiDAR e tecnologias de navegação autônoma.</p>
    <div class="footer-links">
      <a href="#sobre">Sobre</a>
      <a href="#funcionamento">Funcionamento</a>
      <a href="#specs">Especificações</a>
      <a href="#aplicacoes">Aplicações</a>
      <a href="#faq">FAQ</a>
    </div>
    <div class="copyright">
      © 2026 LDS.Tech — Conteúdo desenvolvido para fins educacionais. Todas as marcas mencionadas pertencem aos seus respectivos proprietários.
    </div>
  </div>
</footer>

<script>
  // FAQ Accordion
  document.querySelectorAll('.faq-question').forEach(q => {
    q.addEventListener('click', () => {
      const item = q.parentElement;
      const isActive = item.classList.contains('active');
      document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('active'));
      if (!isActive) item.classList.add('active');
    });
  });

  // Fechar menu mobile ao clicar em link
  document.querySelectorAll('.nav-links a').forEach(link => {
    link.addEventListener('click', () => {
      document.getElementById('navLinks').classList.remove('active');
    });
  });

  // Animação ao scroll (Intersection Observer)
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.style.opacity = '1';
        entry.target.style.transform = 'translateY(0)';
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.step, .app-card, .compare-card, .faq-item').forEach(el => {
    el.style.opacity = '0';
    el.style.transform = 'translateY(20px)';
    el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
    observer.observe(el);
  });
</script>

</body>
</html>
