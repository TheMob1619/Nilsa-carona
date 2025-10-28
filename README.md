# Nilsa-Carona
O Projecto Social Nilsa Carona é uma iniciativa comunitária dedicada a fortalecer a segurança alimentar e o empoderamento de raparigas em idade escolar. Através da integração de alimentação escolar saudável e práticas agrícolas sustentáveis, o projeto cria oportunidades de crescimento, aprendizagem e dignidade nas comunidades rurais.
<!doctype html>
<html lang="pt-MZ">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Projecto Social Nilsa Carona</title>
  <meta name="description" content="Projecto Social Nilsa Carona — Nutrir o corpo. Educar a mente. Transformar a comunidade." />
  <style>
    /* ---- Reset ---- */
    :root{
      --green:#4C8C4A;
      --brown:#A67C52;
      --white:#ffffff;
      --glass: rgba(255,255,255,0.08);
      --max-width:1100px;
    }
    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%;font-family:Inter, "Segoe UI", Roboto, Arial, sans-serif;color:var(--white);background:#000}
    a{color:inherit;text-decoration:none}
    img{max-width:100%;height:auto;display:block}

    /* ---- Hero ---- */
    .hero{position:relative;height:100vh;min-height:640px;background-size:cover;background-position:center;display:flex;align-items:center;justify-content:center}
    .overlay{position:absolute;inset:0;background:linear-gradient(to bottom, rgba(0,0,0,0.45), rgba(0,0,0,0.6));}
    .hero-inner{position:relative;z-index:2;text-align:center;max-width:900px;padding:40px}
    .logo{width:120px;height:120px;margin:0 auto 18px;border-radius:12px;background:rgba(255,255,255,0.95);display:flex;align-items:center;justify-content:center;overflow:hidden}
    .site-title{letter-spacing:6px;font-weight:700;font-size:28px;margin-bottom:10px}
    .tagline{font-size:15px;opacity:0.95;margin-bottom:24px}

    /* Buttons stack */
    .btn-stack{display:inline-flex;flex-direction:column;gap:12px;margin-top:14px}
    .btn{background:transparent;border:1px solid rgba(255,255,255,0.35);padding:14px 36px;border-radius:8px;color:var(--white);font-weight:600;letter-spacing:1px;cursor:pointer;min-width:200px}
    .btn:hover{background:rgba(255,255,255,0.06)}

    /* content container */
    .container{max-width:var(--max-width);margin:0 auto;padding:60px 20px;color:#222;background:#fff;border-radius:12px}
    main{background:#fafafa}

    section{padding:64px 20px}
    .section-title{font-size:20px;color:#222;margin-bottom:18px;font-weight:700}
    .two-col{display:grid;grid-template-columns:1fr 1fr;gap:28px;align-items:start}
    p{line-height:1.6;color:#333}

    /* Contact & Donate */
    .contact-grid{display:grid;grid-template-columns:1fr 360px;gap:28px}
    .contact-card{background:#fff;padding:20px;border-radius:8px;box-shadow:0 6px 18px rgba(0,0,0,0.06)}

    .donate-qr{display:flex;flex-direction:column;align-items:center;gap:12px}
    .qr{width:200px;height:200px;background:#eee;border-radius:8px;display:flex;align-items:center;justify-content:center;color:#999}

    footer{padding:20px;text-align:center;color:#ddd}

    /* Responsive */
    @media(max-width:900px){
      .two-col{grid-template-columns:1fr}
      .contact-grid{grid-template-columns:1fr}
      .hero{min-height:640px}
      .logo{width:92px;height:92px}
      .site-title{font-size:20px}
      .btn{min-width:160px;padding:12px 20px}
    }
  </style>
</head>
<body>

  <!--
    INSTRUÇÕES RÁPIDAS:
    - Substitui a imagem de fundo do .hero via atributo style (veja abaixo).
    - Para usar no Google Sites: exporta este ficheiro e faz upload como "Arquivo HTML" não é suportado diretamente; em vez disso usa-o como referência ou hospeda em serviço gratuito (GitHub Pages, Netlify) ou usa a versão que o assistant pode montar em Google Sites manualmente.
    - Substitui o logo em .logo (coloca um <img src="..."> no interior).
    - No botão "Doar" coloca o link para PayPal.me, M-Pesa, e-mola etc.
    - QR Code: gera um QR com o link de pagamento e substitui a imagem dentro .qr
  -->

  <header class="hero" id="home" style="background-image:url('https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1900&auto=format&fit=crop&ixlib=rb-4.0.3&s=3a9d1b1a7b2b1b8a4f3e2c8b9c1d2a3f');">
    <div class="overlay"></div>
    <div class="hero-inner">
      <div class="logo" aria-hidden="true">
        <!-- Substitui por: <img src="/path/to/logo.png" alt="Logo Nilsa Carona" style="width:86%;height:auto;"> -->
        <svg width="72" height="72" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect width="24" height="24" rx="4" fill="#4C8C4A"></rect>
          <text x="50%" y="55%" dominant-baseline="middle" text-anchor="middle" font-size="10" fill="#fff" font-family="sans-serif">NC</text>
        </svg>
      </div>
      <h1 class="site-title">PROJECTO SOCIAL NILSA CARONA</h1>
      <p class="tagline">Nutrir o corpo. Educar a mente. Transformar a comunidade.</p>

      <div class="btn-stack" role="navigation" aria-label="Menu principal">
        <a class="btn" href="#quem-somos">Quem Somos</a>
        <a class="btn" href="#actividades">Actividades</a>
        <a class="btn" href="#contactos">Contactos</a>
        <a class="btn" href="#doacoes">Doações</a>
      </div>
    </div>
  </header>

  <main>

    <section id="quem-somos">
      <div class="container">
        <div class="section-title">Quem Somos</div>
        <div class="two-col">
          <div>
            <p><strong>Missão:</strong> Promover a segurança alimentar e o empoderamento de raparigas em idade escolar, aliando alimentação saudável nas escolas a práticas sustentáveis de agricultura comunitária.</p>
            <p><strong>Visão:</strong> Comunidades sustentáveis, crianças nutridas e raparigas empoderadas com oportunidades de aprendizagem e liderança.</p>
            <p><strong>Valores:</strong> Solidariedade, Sustentabilidade, Igualdade de género, Educação e Participação comunitária.</p>
          </div>
          <div>
            <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=9d8a4a8f0a0e4b5d" alt="Equipa e comunidade" />
          </div>
        </div>
      </div>
    </section>

    <section id="actividades">
      <div class="container">
        <div class="section-title">Actividades</div>
        <div class="two-col">
          <div>
            <h3>Alimentação Escolar Nutritiva</h3>
            <p>Fornecimento de refeições diárias nas escolas, com inclusão de produtos frescos vindos das hortas locais. Envolvimento das mães e voluntárias no preparo e distribuição.</p>

            <h3 style="margin-top:14px">Agrofloresta Comunitária</h3>
            <p>Capacitação de agricultores locais em técnicas agroflorestais, criação de viveiros e hortas escolares para abastecer as cantinas e gerar renda local.</p>

            <h3 style="margin-top:14px">Educação & Empoderamento</h3>
            <p>Oficinas para raparigas sobre saúde, higiene menstrual, direitos e liderança; distribuição de kits de higiene; formação de clubes de liderança nas escolas.</p>
          </div>
          <div>
            <img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?q=80&w=900&auto=format&fit=crop&ixlib=rb-4.0.3&s=3c4a1f1f2a2f3f4e" alt="Horta comunitaria" />
          </div>
        </div>
      </div>
    </section>

    <section id="contactos">
      <div class="container">
        <div class="section-title">Contactos</div>
        <div class="contact-grid">
          <div>
            <div class="contact-card">
              <p><strong>Localização:</strong> Comunidades próximas de Majune Safaris, Niassa – Moçambique</p>
              <p><strong>Telefone:</strong> +258 XXX XXX XXX</p>
              <p><strong>Email:</strong> nilsacarona.projeto@gmail.com</p>
              <p><strong>Redes:</strong> Facebook / Instagram @NilsaCaronaProject</p>

              <hr style="margin:14px 0;border:none;border-top:1px solid #eee">

              <p><strong>Envie uma mensagem</strong></p>
              <!--
                Para incorporar um Google Form:
                1) Crie um Form no forms.google.com
                2) Em 'Enviar' -> 'Incorporar' copie o iframe
                3) Substitua o <div id="form-area"> pelo iframe do form
              -->
              <div id="form-area">
                <p style="color:#777;font-size:14px">(Substitua este bloco pelo iframe do Google Forms. Exemplos: &lt;iframe src="FORM_URL" width="100%" height="600"&gt;&lt;/iframe&gt;)</p>
              </div>
            </div>
          </div>

          <aside>
            <div class="contact-card">
              <div style="text-align:center">
                <strong>Doações rápidas</strong>
                <p style="color:#666;margin-top:8px">Escaneie o QR ou clique em 'Doar agora' para apoiar nossos programas.</p>
                <div class="donate-qr">
                  <div class="qr">QR CODE</div>
                  <a class="btn" href="#doacoes">Doar agora</a>
                </div>
              </div>
            </div>
          </aside>
        </div>
      </div>
    </section>

    <section id="doacoes">
      <div class="container">
        <div class="section-title">Doações</div>
        <div class="two-col">
          <div>
            <p>As doações permitem-nos comprar sementes, ferramentas, materiais escolares, kits de higiene e apoiar a cantina escolar. Cada contribuição, por menor que seja, faz diferença.</p>

            <h4>Como doar</h4>
            <ol>
              <li>Via M-Pesa / e-Mola: envie para o número +258 XXX XXX XXX (indique 'Doação Nilsa').</li>
              <li>Via PayPal: visite <a href="https://paypal.me/SEU_USUARIO" target="_blank">https://paypal.me/SEU_USUARIO</a> e faça a doação.</li>
              <li>Transferência bancária: Banco XXXXX - Conta: 00000000 - NIB: 000000000</li>
            </ol>

            <p style="margin-top:12px">Se preferir, envie-nos um email para <a href="mailto:nilsacarona.projeto@gmail.com">nilsacarona.projeto@gmail.com</a> com o comprovativo da doação para emitirmos um recibo.</p>

            <p style="margin-top:12px"><strong>Atenção:</strong> Substitua os dados aqui pelos teus dados reais antes de publicar.</p>
          </div>
          <div>
            <div class="contact-card">
              <p style="font-weight:700">Doação rápida</p>
              <p style="color:#666">Clique no botão abaixo para abrir o método de pagamento.</p>
              <a class="btn" href="https://paypal.me/SEU_USUARIO" target="_blank">Doar via PayPal</a>

              <div style="margin-top:18px;text-align:center">
                <p style="color:#666;margin-bottom:8px">Ou escaneie este QR:</p>
                <div class="qr">QR CODE</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <p>© Projecto Social Nilsa Carona • Todos os direitos reservados</p>
  </footer>

  <script>
    // Smooth scrolling for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click',(e)=>{
        const href = a.getAttribute('href');
        if(href.length>1){
          e.preventDefault();
          const target=document.querySelector(href);
          if(target) target.scrollIntoView({behavior:'smooth',block:'start'});
        }
      });
    });
  </script>
</body>
</html>
