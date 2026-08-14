<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Programa do Culto - O Amor que Liberta</title>
  
  <!-- Fonts do Google -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700;800&family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,600&family=Great+Vibes&family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">
  
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: #f0e8d9;
      font-family: 'Cormorant Garamond', serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px 0;
    }

    .card {
      width: 100%;
      max-width: 500px;
      background: linear-gradient(135deg, #fffbf2 0%, #f7ecd7 100%);
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
      border-radius: 4px;
      overflow: hidden;
      position: relative;
      color: #0b1f3a;
    }

    /* Cabeçalho */
    .header {
      padding: 12px 18px 3px 18px;
      text-align: center;
      position: relative;
    }

    .header h1 {
      font-family: 'Cinzel', serif;
      font-size: 2.35rem;
      letter-spacing: 4px;
      color: #0b1f3b;
      font-weight: 800;
      line-height: 1;
      margin-bottom: 0;
    }

    .divider-gold {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      margin: 1px 0 3px 0;
    }

    .divider-gold::before, .divider-gold::after {
      content: "";
      height: 1px;
      width: 80px;
      background: linear-gradient(to right, transparent, #c5a059, transparent);
    }

    .divider-gold i {
      color: #c5a059;
      font-size: 0.8rem;
    }

    .subtitle {
      font-family: 'Great Vibes', cursive;
      font-size: 1.7rem;
      color: #b08945;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .subtitle i {
      font-size: 1.4rem;
      color: #b08945;
    }

    /* Versículo */
    .verse-box {
      background-color: #0b1f3b;
      color: #ffffff;
      border-radius: 20px;
      padding: 7px 15px;
      margin: 6px auto 10px auto;
      width: 90%;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .verse-box p {
      font-family: 'Montserrat', sans-serif;
      font-size: 0.66rem;
      font-weight: 600;
      letter-spacing: 0.5px;
      line-height: 1.15;
      text-transform: uppercase;
    }

    .verse-box .reference {
      display: block;
      margin-top: 2px;
      font-size: 0.68rem;
      color: #e2c082;
      font-weight: 700;
    }

    /* Lista de Programação */
    .schedule {
      padding: 0 25px;
      position: relative;
    }

    /* Linha vertical pontilhada de guia */
    .schedule::before {
      content: "";
      position: absolute;
      left: 41px;
      top: 10px;
      bottom: 20px;
      width: 1px;
      border-left: 1px dashed rgba(197, 160, 89, 0.4);
      z-index: 1;
    }

    .item {
      display: flex;
      align-items: center;
      padding: 8px 0;
      border-bottom: 1px dotted rgba(197, 160, 89, 0.3);
      position: relative;
      z-index: 2;
    }

    .icon-circle {
      width: 32px;
      height: 32px;
      background-color: #0b1f3b;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #d4af37;
      font-size: 0.85rem;
      flex-shrink: 0;
      margin-right: 15px;
    }

    .time {
      font-family: 'Montserrat', sans-serif;
      font-weight: 600;
      font-size: 0.9rem;
      color: #0b1f3b;
      width: 50px;
      flex-shrink: 0;
    }

    .content {
      flex-grow: 1;
      font-size: 1.05rem;
      color: #0b1f3b;
      font-weight: 600;
      line-height: 1.2;
    }

    .content .bullet {
      color: #b08945;
      margin: 0 4px;
    }

    .person {
      font-size: 0.95rem;
      color: #b08945;
      font-weight: 700;
      text-align: right;
      padding-left: 10px;
      white-space: nowrap;
    }

    /* Destaque do Tema no Sermão */
    .theme-box {
      background-color: #f1e4ce;
      border-radius: 6px;
      padding: 8px 15px;
      margin: 8px 0 8px 97px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .theme-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.3rem;
      font-weight: 700;
      color: #0b1f3b;
    }

    .theme-text {
      font-family: 'Great Vibes', cursive;
      font-size: 1.7rem;
      color: #b08945;
    }

    /* Rodapé */
    .footer {
      background-color: #0b1f3b;
      color: #ffffff;
      padding: 20px 15px;
      margin-top: 30px;
      display: flex;
      justify-content: space-around;
      align-items: center;
      position: relative;
    }

    .footer-col {
      display: flex;
      align-items: center;
      gap: 10px;
      flex: 1;
      justify-content: center;
    }

    .footer-icon {
      font-size: 1.8rem;
      color: #e2c082;
    }

    .footer-text {
      font-family: 'Montserrat', sans-serif;
      font-size: 0.6rem;
      letter-spacing: 1px;
      text-transform: uppercase;
      line-height: 1.3;
    }

    .footer-text .script {
      font-family: 'Great Vibes', cursive;
      text-transform: none;
      font-size: 1.3rem;
      color: #e2c082;
      display: block;
      margin: -2px 0;
    }

    .footer-divider {
      width: 1px;
      height: 35px;
      background-color: rgba(255, 255, 255, 0.2);
    }
  </style>
</head>
<body>

  <div class="card">
    
    <!-- Cabeçalho -->
    <div class="header">
      <h1>CULTO</h1>
      <div class="divider-gold">
        <i class="fa-solid fa-diamond"></i>
      </div>
      <div class="subtitle">
        Iasd Serra Grande <i class="fa-regular fa-heart"></i>
      </div>
      
      <div class="verse-box">
        <p>“Certamente o Senhor Deus não fará coisa alguma, sem primeiro revelar o seu segredo aos seus servos, os profetas.”</p>
        <span class="reference">Amós 3:7</span>
      </div>
    </div>

    <!-- Lista da Programação -->
    <div class="schedule">

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-music"></i></div>
        <div class="time">10:03</div>
        <div class="content">Momentos de Louvor</div>
        <div class="person">Iasmim e Maximiana</div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-music"></i></div>
        <div class="time">10:05</div>
        <div class="content">Hino Nº 506 <span class="bullet">•</span>  Eu Não Preciso Mais Sonhar</div>
        <div class="person"></div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-music"></i></div>
        <div class="time">10:08</div>
        <div class="content">Hino Nº 240 <span class="bullet">•</span> Brilhar por Ti</div>
        <div class="person"></div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-hands-praying"></i></div>
        <div class="time">10:12</div>
        <div class="content">Provai e Vede</div>
        <div class="person"></div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-music"></i></div>
        <div class="time">10:17</div>
        <div class="content">Ofertório:<br>Hino 302 <span class="bullet">•</span> Tudo Entregarei</div>
        <div class="person"></div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-hand-holding-heart"></i></div>
        <div class="time">10:23</div>
        <div class="content">Oração pelas ofertas e dízimos</div>
        <div class="person">Josué</div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-heart"></i></div>
        <div class="time">10:25</div>
        <div class="content">Hino inicial (em pé)<br>278 <span class="bullet">•</span> A Voz de Deus</div>
        <div class="person"></div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-ear-listen"></i></div>
        <div class="time">10:28</div>
        <div class="content">Oração de joelhos (Ouve-nos, Senhor)</div>
        <div class="person">Bruno</div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-microphone"></i></div>
        <div class="time">10:30</div>
        <div class="content">Louvor especial</div>
        <div class="person">Márcia</div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-book-open"></i></div>
        <div class="time">10:35</div>
        <div class="content">Sermão</div>
        <div class="person">Gerson</div>
      </div>

      <!-- Destaque do Tema -->
      <div class="theme-box">
        <span class="theme-title">Tema:</span>
        <span class="theme-text">----</span>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-music"></i></div>
        <div class="time">11:15</div>
        <div class="content">Hino Final/louvor especial:</div>
        <div class="person">Iasmim</div>
      </div>

      <div class="item">
        <div class="icon-circle"><i class="fa-solid fa-hands-praying"></i></div>
        <div class="time">11:20</div>
        <div class="content">Oração Final</div>
        <div class="person">Gerson</div>
      </div>

    </div>

    <!-- Rodapé -->
    <div class="footer">
      <div class="footer-col">
        <i class="fa-regular fa-heart footer-icon"></i>
        <div class="footer-text">
          Fomos Alcançados
          <span class="script">pelo amor</span>
          Para Amar e Servir.
        </div>
      </div>

      <div class="footer-divider"></div>

      <div class="footer-col">
        <i class="fa-solid fa-globe footer-icon"></i>
        <div class="footer-text">
          Levemos esse amor
          <span class="script">ao mundo!</span>
        </div>
      </div>
    </div>

  </div>

</body>
</html>
