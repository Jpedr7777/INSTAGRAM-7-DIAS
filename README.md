<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>InstaRenda Pro — Renda Extra com Instagram</title>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">

<style>
  :root{
    --accent:#ff6b2d;
    --accent-dark:#e64a19;
    --muted:#6b7280;
    --bg:#f7fafc;
    --card:#ffffff;
  }
  *{box-sizing:border-box}
  body{
    font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    margin:0;
    color:#0f172a;
    background: linear-gradient(180deg,#f3f6f9 0%, #ffffff 100%);
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
  }

  /* Top hero with big background image */
  .hero{
    position:relative;
    min-height:62vh;
    display:flex;
    align-items:center;
    justify-content:center;
    color:white;
    text-align:center;
    padding:48px 20px;
    background-image:linear-gradient(90deg, rgba(20,20,20,0.3), rgba(20,20,20,0.15)), url('https://images.unsplash.com/photo-1520975669334-8b14e5d6b5cc?auto=format&fit=crop&w=1600&q=70');
    background-size:cover;
    background-position:center;
  }
  .hero-inner{
    max-width:980px;
    padding:36px;
    border-radius:12px;
  }
  .brand {
    display:inline-block;
    background:rgba(255,255,255,0.08);
    padding:8px 14px;
    border-radius:999px;
    font-weight:600;
    letter-spacing:0.6px;
    margin-bottom:14px;
  }
  h1{
    font-size:clamp(28px,4.6vw,42px);
    margin:8px 0 12px;
    line-height:1.02;
    font-weight:800;
    color:white;
    text-shadow: 0 6px 22px rgba(0,0,0,0.35);
  }
  p.lead{
    margin:0 auto 18px;
    max-width:760px;
    font-size:16px;
    color:rgba(255,255,255,0.95);
  }
  .cta-row{
    display:flex;
    gap:12px;
    justify-content:center;
    margin-top:18px;
    flex-wrap:wrap;
  }
  .btn{
    background:var(--accent);
    color:white;
    border:none;
    padding:14px 20px;
    border-radius:10px;
    font-weight:700;
    cursor:pointer;
    text-decoration:none;
    box-shadow: 0 6px 20px rgba(230,74,25,0.18);
    transition:transform .14s ease, box-shadow .14s ease;
  }
  .btn.secondary{
    background:rgba(255,255,255,0.12);
    color:white;
    font-weight:600;
  }
  .btn:hover{ transform:translateY(-4px) }
  .container{
    max-width:1100px;
    margin: -48px auto 60px;
    padding: 26px;
    background:var(--card);
    border-radius:14px;
    box-shadow:0 20px 50px rgba(12,20,37,0.08);
  }

  /* layout columns */
  .grid{
    display:grid;
    grid-template-columns: 1fr 380px;
    gap:28px;
  }

  /* left content */
  .section{ padding:14px 4px; border-bottom:1px solid #f1f5f9 }
  .section h2{ color:var(--accent-dark); margin:0 0 10px; font-size:20px }
  .muted{ color:var(--muted); font-size:15px }

  /* card on right */
  .card{
    background: linear-gradient(180deg,#ffffff,#fafafa);
    padding:18px;
    border-radius:12px;
    box-shadow:0 8px 22px rgba(12,20,37,0.06);
    position:sticky;
    top:20px;
    align-self:start;
  }
  .price{
    font-size:28px; font-weight:800; color:#0f172a;
  }
  .small{font-size:13px; color:var(--muted)}

  ul.bullets{ padding-left:18px; margin:8px 0 0 }
  ul.bullets li{ margin:10px 0; line-height:1.45; }

  /* content details */
  .module{
    background:#fff;
    border-radius:12px;
    padding:18px;
    margin:12px 0;
    box-shadow:0 8px 18px rgba(12,20,37,0.04);
  }
  .module h3{ margin:0 0 8px; color:#0f172a }
  .module p{ margin:0; color:var(--muted) }

  /* story block */
  .story{
    background: linear-gradient(90deg,#fff7f0,#fff);
    border:1px solid rgba(255,107,45,0.08);
    padding:18px;
    border-radius:10px;
    margin:10px 0 18px;
  }
  .story strong{ color:var(--accent-dark) }

  /* responsive */
  @media (max-width:980px){
    .grid{ grid-template-columns: 1fr; }
    .container{ margin-top:18px; padding:18px; }
    .hero{min-height:56vh}
    .card{ position:relative; top:0; }
  }

  /* smooth anchor scroll effect */
  html { scroll-behavior:smooth; }
  nav.topbar{
    position:fixed; left:0; right:0; top:0; z-index:999;
    display:flex; justify-content:center; padding:10px 20px;
    background:linear-gradient(180deg, rgba(255,255,255,0.95), rgba(255,255,255,0.8));
    box-shadow:0 4px 18px rgba(12,20,37,0.06);
  }
  .topbar .inner{ width:1100px; display:flex; align-items:center; justify-content:space-between; gap:12px }
  .topbar .links a{ color:#0f172a; text-decoration:none; margin-left:14px; font-weight:600; font-size:14px }
  .logo-compact{ font-weight:800; color:var(--accent-dark) }
</style>
</head>
<body>

<!-- Top navigation -->
<nav class="topbar" aria-label="top navigation">
  <div class="inner">
    <div class="logo-compact">InstaRenda Pro</div>
    <div class="links">
      <a href="#about">Sobre</a>
      <a href="#program">Programa</a>
      <a href="#bonus">Bônus</a>
      <a href="#faq">FAQ</a>
      <a href="#buy" class="btn" style="padding:8px 12px; font-size:14px;">Comprar</a>
    </div>
  </div>
</nav>

<!-- Hero -->
<section class="hero" role="banner" aria-label="Apresentação">
  <div class="hero-inner">
    <div class="brand">InstaRenda Pro</div>
    <h1>Transforme seu Instagram em uma fonte de renda — mesmo começando do zero</h1>
    <p class="lead">Um método prático e testado para quem quer ganhar renda extra usando apenas o celular. Passo a passo, scripts, modelos e estratégia de 7 dias para você começar a vender no Direct.</p>

    <div class="cta-row">
      <!-- NOTE: replace YOUR_PDF_LINK_HERE.pdf with a public HTTPS link to your PDF -->
      <a class="btn" href="YOUR_PDF_LINK_HERE.pdf" download>📥 BAIXAR AGORA (PDF)</a>
      <a class="btn secondary" href="#program">Ver o Conteúdo Completo</a>
    </div>

    <div style="margin-top:18px; color:rgba(255,255,255,0.9); font-size:13px">
      <em>Entrega imediata em PDF — incl. templates e scripts prontos.</em>
    </div>
  </div>
</section>

<!-- Main container -->
<main class="container" role="main">

  <div class="grid">

    <!-- LEFT: main long content -->
    <div>

      <!-- About / Story -->
      <section id="about" class="section">
        <h2>Minha história</h2>
        <div class="story">
          <!-- You asked to include the example exactly -->
          <p><strong>Meu nome é &gt;&gt;&gt;</strong></p>
          <p><strong>Tenho 21 anos e já fiz R$100.000 com essas técnicas.</strong></p>
        </div>

        <p class="muted">Esta é a base do método <strong>InstaRenda Pro</strong>: simples, escalável e construída para quem começa do zero. Abaixo você encontra todo o programa explicado, módulo por módulo — pronto para aplicar hoje mesmo.</p>
      </section>

      <!-- Program details -->
      <section id="program" class="section">
        <h2>Conteúdo do Programa — explicado</h2>

        <div class="module" aria-labelledby="m1">
          <h3 id="m1">1. Como transformar o seu perfil do Instagram em um perfil profissional</h3>
          <p class="muted">
            A primeira impressão conta. Neste módulo você vai aprender:
          </p>
          <ul class="bullets">
            <li><strong>Bio que converte:</strong> como escrever uma bio curta que comunica valor e chama para ação (modelo pronto).</li>
            <li><strong>Foto de perfil e identidade visual:</strong> o que transmitir com a imagem e como escolher cores de destaque.</li>
            <li><strong>Destaques estratégicos:</strong> o que colocar nos highlights para provar autoridade e facilitar vendas.</li>
            <li><strong>SEO no Instagram:</strong> usar palavras-chave no nome e na descrição para ser encontrado.</li>
          </ul>
        </div>

        <div class="module" aria-labelledby="m2">
          <h3 id="m2">2. Nichos mais fáceis e lucrativos para iniciantes</h3>
          <p class="muted">
            Nem todo nicho é igual. Vou te mostrar os nichos com maior chance de conversão para quem está começando:
          </p>
          <ul class="bullets">
            <li><strong>Renda extra / microserviços:</strong> público com intenção de compra alta.</li>
            <li><strong>Saúde & bem-estar (simplificados):</strong> produtos de alta demanda, com provas sociais.</li>
            <li><strong>Hobbies monetizáveis (pets, culinária, beleza):</strong> nichos amplos e fáceis de segmentar.</li>
            <li>Cada nicho vem com exemplos de produtos e onde encontrá-los (links e critérios de escolha).</li>
          </ul>
        </div>

        <div class="module" aria-labelledby="m3">
          <h3 id="m3">3. Como criar conteúdos que atraem seguidores e geram vendas</h3>
          <p class="muted">
            Conteúdo com objetivo: atrair, engajar, converter. Neste módulo:
          </p>
          <ul class="bullets">
            <li><strong>Tipos de post que funcionam:</strong> conteúdo de valor, prova social, engajamento e oferta.</li>
            <li><strong>Roteiro para Reels e Carrossel:</strong> estrutura passo a passo para prender atenção até o CTA.</li>
            <li><strong>Calendário simples:</strong> modelo de 7 dias para postar sem perder consistência.</li>
            <li><strong>Templates editáveis:</strong> 10 modelos prontos para copiar e usar (já incluídos no download).</li>
          </ul>
        </div>

        <div class="module" aria-labelledby="m4">
          <h3 id="m4">4. Como encontrar os produtos certos para promover</h3>
          <p class="muted">
            Produtos certos = vendas. Aqui você aprende:
          </p>
          <ul class="bullets">
            <li><strong>Critérios de escolha:</strong> procura por prova social, taxa de conversão e comissão.</li>
            <li><strong>Onde buscar:</strong> marketplaces, programas de afiliados e produtos de baixa resistência à compra.</li>
            <li><strong>Testes rápidos:</strong> como validar um produto em 3 posts antes de escalar.</li>
          </ul>
        </div>

        <div class="module" aria-labelledby="m5">
          <h3 id="m5">5. Como vender no Direct usando mensagens prontas</h3>
          <p class="muted">
            Conversas que convertem sem parecer “vendedor chato”:
          </p>
          <ul class="bullets">
            <li><strong>Abertura amigável:</strong> frases iniciais para iniciar diálogo sem pressão.</li>
            <li><strong>Scripts de objeção:</strong> respostas para as 5 objeções mais comuns.</li>
            <li><strong>Fechamento natural:</strong> técnicas para apresentar oferta e fechar a venda com segurança.</li>
            <li>Inclui exemplos práticos e modelos prontos para copiar/colar.</li>
          </ul>
        </div>

        <div class="module" aria-labelledby="m6">
          <h3 id="m6">6. Como aplicar a estratégia dos 7 dias para ganhar seus primeiros resultados</h3>
          <p class="muted">
            Plano diário simples para quem quer resultado rápido:
          </p>
          <ol class="bullets">
            <li><strong>Dia 1:</strong> ajuste de perfil e bio; definir oferta.</li>
            <li><strong>Dia 2:</strong> criação de 5 conteúdos de valor (modelos inclusos).</li>
            <li><strong>Dia 3:</strong> identificar 1 produto para promover e preparar material.</li>
            <li><strong>Dia 4:</strong> post estratégico + stories com CTA.</li>
            <li><strong>Dia 5:</strong> abrir 20 conversas no Direct com script.</li>
            <li><strong>Dia 6:</strong> nutrir leads e enviar provas sociais.</li>
            <li><strong>Dia 7:</strong> fazer 1 oferta direta e repetir ciclo.</li>
          </ol>
        </div>

        <div class="module" aria-labelledby="m7">
          <h3 id="m7">7. O passo a passo para começar do zero, mesmo sem experiência</h3>
          <p class="muted">
            Checklist prático, incluindo:
          </p>
          <ul class="bullets">
            <li>Definir público-alvo em 10 minutos</li>
            <li>Montar perfil otimizado (bio, foto, highlights)</li>
            <li>Criar 5 peças de conteúdo no mesmo dia</li>
            <li>Testar um produto em 7 dias</li>
            <li>Como escalar quando as primeiras vendas acontecerem</li>
          </ul>
        </div>

      </section>

      <!-- Bonus -->
      <section id="bonus" class="section">
        <h2>Bônus inclusos</h2>
        <div class="module">
          <h3>Material extra</h3>
          <ul class="bullets">
            <li>10 modelos de posts prontos (PSD/PNG)</li>
            <li>Scripts de mensagens para Direct (copiar/colar)</li>
            <li>Lista com 20 produtos e onde encontrá-los</li>
          </ul>
        </div>
      </section>

      <!-- FAQ -->
      <section id="faq" class="section">
        <h2>Perguntas Frequentes</h2>

        <div class="module">
          <h3>Preciso aparecer nos vídeos?</h3>
          <p class="muted">Não — há estratégias sem precisar mostrar o rosto. O método inclui opções para quem prefere não aparecer.</p>
        </div>

        <div class="module">
          <h3>Quanto tempo até a primeira venda?</h3>
          <p class="muted">Muitos aplicam e vendem dentro da primeira semana com consistência; depende do esforço e nicho escolhido.</p>
        </div>

        <div class="module">
          <h3>Posso revender ou ensinar o método?</h3>
          <p class="muted">A licença do material será definida por você — se for material próprio, lembre-se de definir direitos de uso para clientes.</p>
        </div>
      </section>

    </div>

    <!-- RIGHT: purchase card -->
    <aside class="card" aria-label="compra rápida">
      <div style="display:flex; gap:12px; align-items:center;">
        <div style="width:72px; height:72px; border-radius:12px; background:linear-gradient(135deg,var(--accent),var(--accent-dark)); display:flex; align-items:center; justify-content:center; color:white; font-weight:800; font-size:18px;">IR</div>
        <div>
          <div style="font-size:14px; color:var(--muted)">Guia Completo</div>
          <div class="price">R$29</div>
          <div class="small">Pagamento 100% seguro • Entrega imediata</div>
        </div>
      </div>

      <div style="margin-top:14px">
        <!-- NOTE: replace href with your real payment/link endpoint OR Kiwify product link -->
        <a class="btn" href="YOUR_PAYMENT_OR_KIWI_LINK_HERE">Comprar agora</a>
        <a class="btn" style="background:#fff; color:var(--accent-dark); border:1px solid rgba(230,74,25,0.12); margin-top:10px; display:block; text-align:center" href="YOUR_PDF_LINK_HERE.pdf" download>📥 Baixar amostra grátis</a>
      </div>

      <div style="margin-top:18px; font-size:13px; color:var(--muted)">
        <strong>Garantia:</strong> 7 dias de reembolso incondicional.
      </div>

      <div style="margin-top:14px; font-size:13px; color:var(--muted)">
        <strong>Suporte:</strong> contato via Instagram ou e-mail.
      </div>
    </aside>

  </div>

  <!-- Footer -->
  <footer style="margin-top:26px; text-align:center; padding:22px 8px; color:var(--muted); font-size:14px">
    <div style="max-width:900px; margin:0 auto">
      © <strong>InstaRenda Pro</strong> — Método prático para renda extra via Instagram. <br>
      Substitua os links de pagamento e download pelos seus links oficiais antes de publicar.
    </div>
  </footer>

</main>

<script>
  // Smooth minor UX: track hash for buttons
  (function(){
    // If the user hasn't replaced the placeholders, warn in console
    if(location.href.indexOf('YOUR_PDF_LINK_HERE.pdf') !== -1){
      console.debug('Lembre-se de substituir YOUR_PDF_LINK_HERE.pdf pelo link HTTPS real do seu PDF.');
    }
  })();
</script>

</body>
</html>
