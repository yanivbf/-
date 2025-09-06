<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>טרצו בריצון - אמנות הטרצו לבית ולעסק</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" crossorigin="anonymous" />
  <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;700&display=swap" rel="stylesheet" />
  <style>
    *,*::before,*::after{box-sizing:border-box}
    html,body{margin:0;padding:0;max-width:100%;overflow-x:hidden;scroll-behavior:smooth}
    :root{--header-h:76px}
    body{font-family:'Heebo',sans-serif;background:#0f172a;color:#e5e7eb;display:flex;flex-direction:column;min-height:100svh}
    main{flex:1}
    [id]{scroll-margin-top:calc(var(--header-h) + 10px)}
    .wrap{width:100%;max-width:1200px;margin:0 auto;padding:0 24px}
    .site-header{position:fixed;inset-inline:0;top:0;height:var(--header-h);background:rgba(15,23,42,.9);backdrop-filter:blur(6px);z-index:1000}
    .nav-inner{height:100%}
    .nav-link{display:inline-block;padding:.5rem .75rem;color:#d1d5db;transition:color .2s}
    .nav-link:hover{color:#a5b4fc}
    .hero{min-height:100svh;display:flex;align-items:center;justify-content:center;text-align:center;padding-top:calc(var(--header-h) + 24px);
      background-image:linear-gradient(rgba(15,23,42,.65),rgba(15,23,42,.65)),url('https://images.unsplash.com/photo-1601633513364-4dd2a159937a?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.0.3');
      background-size:cover;background-position:center}
    .section{padding:80px 0}
    .btn-primary{background:#4f46e5;color:#fff;padding:.75rem 1.5rem;border-radius:.5rem;font-weight:700;box-shadow:0 2px 6px rgba(0,0,0,.25);transition:.2s}
    .btn-primary:hover{background:#4338ca}
    .btn-secondary{background:transparent;color:#c7d2fe;border:1px solid #6366f1;padding:.75rem 1.5rem;border-radius:.5rem;font-weight:700;transition:.2s}
    .btn-secondary:hover{background:#6366f1;color:#fff}
    h1{font-size:clamp(2rem,4vw,3.75rem)}
    h2{font-size:clamp(1.5rem,3vw,2.5rem)}
    .text-gradient{background:linear-gradient(to right,#4F46E5,#9333EA);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text;color:transparent}
    footer{background:#111827;border-top:1px solid #374151}
    footer .wrap{text-align:center}
    .whatsapp-bubble{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom));right:20px;background:#25D366;color:#fff;border-radius:50%;width:58px;height:58px;display:flex;align-items:center;justify-content:center;font-size:26px;box-shadow:0 4px 10px rgba(0,0,0,.25);z-index:2147483647;transition:transform .25s}
    .whatsapp-bubble:hover{transform:scale(1.08)}
    .ai-chat-widget{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom));left:20px;z-index:2147483646}
    .ai-chat-trigger{background:#6366f1;color:#fff;width:58px;height:58px;border-radius:50%;border:none;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 12px rgba(0,0,0,.25);transition:transform .25s}
    .ai-chat-trigger:hover{transform:scale(1.08)}
    .ai-chat-window{position:absolute;bottom:72px;left:0;width:340px;max-width:90vw;height:74vh;max-height:520px;background:#fff;border-radius:14px;box-shadow:0 10px 25px rgba(0,0,0,.3);display:flex;flex-direction:column;overflow:hidden;transform:scale(.95);opacity:0;transition:transform .2s,opacity .2s;transform-origin:bottom left;pointer-events:none}
    .ai-chat-window.active{transform:scale(1);opacity:1;pointer-events:auto}
    .ai-chat-header{background:#6366f1;color:#fff;padding:12px 16px;font-weight:700}
    .ai-chat-messages{flex:1;padding:14px;overflow-y:auto;display:flex;flex-direction:column;gap:10px;background:#111827}
    .ai-chat-message{max-width:80%;padding:8px 12px;border-radius:18px;line-height:1.4;font-size:.95rem}
    .ai-chat-message.user{background:#e0e7ff;color:#1e3a8a;align-self:flex-end;border-bottom-right-radius:4px}
    .ai-chat-message.bot{background:#374151;color:#e5e7eb;align-self:flex-start;border-bottom-left-radius:4px}
    .ai-chat-form{border-top:1px solid #e5e7eb;padding:10px;display:flex;gap:10px;background:#fff}
    .ai-chat-input{flex:1;border:1px solid #d1d5db;border-radius:20px;padding:8px 14px;font-size:14px;color:#1f2937}
    .ai-chat-send{background:#6366f1;border:none;color:#fff;border-radius:50%;width:40px;height:40px;cursor:pointer;display:flex;align-items:center;justify-content:center}
    .typing-indicator span{height:8px;width:8px;background:#9ca3af;border-radius:50%;display:inline-block;animation:wave 1.3s infinite;margin-left:4px}
    .typing-indicator span:nth-of-type(2){animation-delay:.2s}
    .typing-indicator span:nth-of-type(3){animation-delay:.4s}
    @keyframes wave{0%,60%,100%{transform:initial}30%{transform:translateY(-7px)}}
  </style>
</head>
<body>
  <header class="site-header shadow-lg">
    <nav class="wrap nav-inner flex items-center justify-between">
      <a href="#home" class="text-2xl md:text-3xl font-bold text-gradient" aria-label="לוגו טרצו בריצון">טרצו בריצון</a>
      <div class="hidden lg:flex items-center space-x-2 space-x-reverse">
        <a href="#home" class="nav-link">ראשי</a>
        <a href="#about" class="nav-link">אודות</a>
        <a href="#services" class="nav-link">שירותים</a>
        <a href="#testimonials" class="nav-link">לקוחות</a>
        <a href="#faq" class="nav-link">שאלות</a>
        <a href="#contact" class="nav-link">צור קשר</a>
        <a href="https://quick-three-891901.framer.app/" target="_blank" rel="noopener" class="btn-primary ml-2">אתר החברה</a>
        <a href="https://quick-three-891901.framer.app/page" target="_blank" rel="noopener" class="btn-secondary">קטלוג</a>
      </div>
      <button id="menu-toggle" class="lg:hidden text-gray-300" aria-label="פתח תפריט"><i class="fas fa-bars text-2xl"></i></button>
    </nav>
    <div id="mobile-menu" class="lg:hidden hidden bg-gray-800 shadow">
      <nav class="wrap py-3 flex flex-col">
        <a class="nav-link" href="#home">ראשי</a>
        <a class="nav-link" href="#about">אודות</a>
        <a class="nav-link" href="#services">שירותים</a>
        <a class="nav-link" href="#testimonials">לקוחות</a>
        <a class="nav-link" href="#faq">שאלות</a>
        <a class="nav-link" href="#contact">צור קשר</a>
        <a class="btn-primary mt-3 text-center" href="https://quick-three-891901.framer.app/" target="_blank" rel="noopener">אתר החברה</a>
        <a class="btn-secondary mt-2 text-center" href="https://quick-three-891901.framer.app/page" target="_blank" rel="noopener">קטלוג</a>
      </nav>
    </div>
  </header>

  <main>
    <section id="home" class="hero">
      <div class="wrap">
        <h1 class="font-extrabold leading-tight mb-6 text-gradient">טרצו בריצון: האמנות שברצפה, המומחיות שבפרטים.</h1>
        <p class="text-xl md:text-2xl text-gray-300 mb-10 max-w-2xl mx-auto">מומחים בשימור, שיחזור ויציקת רצפות, מדרגות וספי טרצו בסטנדרטים הגבוהים ביותר. נשלב מסורת עם חדשנות ליצירת המראה המושלם עבורכם.</p>
        <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-4 sm:space-x-reverse">
          <a href="#contact" class="btn-primary">קבלו הצעת מחיר</a>
          <a href="#services" class="btn-secondary">גלו את קסם הטרצו</a>
        </div>
      </div>
    </section>

    <section id="about" class="section bg-gray-800">
      <div class="wrap text-center">
        <h2 class="font-bold mb-6 text-gradient">מומחיות טרצו ללא פשרות</h2>
        <p class="text-lg text-gray-300 max-w-3xl mx-auto">בטרצו בריצון אנו מתמחים בכל סוגי הטרצו מוזאיקה – משימור קפדני של רצפות עתיקות ועד יציקה מודרנית של מדרגות, ספים ואלמנטים אדריכליים. שילוב של מסורת עם חדשנות לקבלת תוצאה מושלמת ועמידה.</p>
      </div>
    </section>

    <section id="services" class="section bg-gray-900">
      <div class="wrap text-center">
        <h2 class="font-bold mb-10 text-gradient">השירותים שלנו</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-recycle text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">שימור ושיחזור טרצו</h3><p class="text-gray-300">החייאת רצפות טרצו עתיקות תוך שמירה על הערך ההיסטורי והיופי המקורי.</p></div>
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-hammer text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">יציקות מותאמות אישית</h3><p class="text-gray-300">רצפות, מדרגות וספים בעיצוב מדויק המותאם לחלל שלכם.</p></div>
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-palette text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">התאמת צבעים ואגריגטים</h3><p class="text-gray-300">שילובים אינסופיים ליצירת מראה ייחודי ומדויק.</p></div>
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-gem text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">פוליש וליטוש</h3><p class="text-gray-300">החזרת הברק והעמידות של הטרצו לאורך שנים.</p></div>
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-wrench text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">ערכות DIY</h3><p class="text-gray-300">פתרונות איכותיים לקבלנים ולפרטיים בליווי הדרכה.</p></div>
          <div class="bg-gray-800 p-8 rounded-lg shadow-lg"><i class="fas fa-shield-alt text-4xl text-indigo-500 mb-4"></i><h3 class="text-xl font-semibold mb-2">ייעוץ סילרים</h3><p class="text-gray-300">בחירת הסילר הנכון להגנה מיטבית מפני כתמים ושחיקה.</p></div>
        </div>
      </div>
    </section>

    <section id="testimonials" class="section bg-gray-800">
      <div class="wrap text-center max-w-4xl">
        <h2 class="font-bold mb-10 text-gradient">לקוחות ממליצים</h2>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="bg-gray-900 p-6 rounded-lg shadow"><p class="italic text-gray-300 mb-4">"מקצועיות ושירות מדהימים – הרצפה נראית חדשה!"</p><p class="text-indigo-400 font-semibold">שרה כהן, תל‑אביב</p></div>
          <div class="bg-gray-900 p-6 rounded-lg shadow"><p class="italic text-gray-300 mb-4">"ערכות DIY חסכו לנו זמן וכסף – מומלץ."</p><p class="text-indigo-400 font-semibold">דוד לוי, חיפה</p></div>
          <div class="bg-gray-900 p-6 rounded-lg shadow"><p class="italic text-gray-300 mb-4">"מדרגות טרצו מרהיבות – מעל ומעבר לציפיות."</p><p class="text-indigo-400 font-semibold">יעל ואלון, נתניה</p></div>
        </div>
      </div>
    </section>

    <section id="faq" class="section bg-gray-900">
      <div class="wrap text-center max-w-3xl">
        <h2 class="font-bold mb-8 text-gradient">שאלות נפוצות</h2>
        <details class="bg-gray-800 p-5 rounded-lg shadow mb-4 border border-gray-700">
          <summary class="cursor-pointer font-semibold text-white">כמה זמן לוקח פרויקט?</summary>
          <p class="text-gray-300 mt-3">תלוי בהיקף ובמורכבות. לאחר ביקור ראשוני תקבלו לוח זמנים מדויק.</p>
        </details>
        <details class="bg-gray-800 p-5 rounded-lg shadow mb-4 border border-gray-700">
          <summary class="cursor-pointer font-semibold text-white">האם מתאים גם לחוץ?</summary>
          <p class="text-gray-300 mt-3">כן. יחד עם סילר מתאים הטרצו עמיד גם בחוץ.</p>
        </details>
        <details class="bg-gray-800 p-5 rounded-lg shadow border border-gray-700">
          <summary class="cursor-pointer font-semibold text-white">איך מתחזקים?</summary>
          <p class="text-gray-300 mt-3">ניקוי עדין ויישום סילר מקצועי כל כמה שנים לשמירה על הברק.</p>
        </details>
      </div>
    </section>

    <section id="contact" class="section bg-gray-800">
      <div class="wrap text-center max-w-4xl">
        <h2 class="font-bold mb-8 text-gradient">צרו קשר</h2>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div class="bg-gray-900 p-7 rounded-lg shadow">
            <h3 class="text-xl font-semibold mb-4">פרטי יצירת קשר</h3>
            <ul class="space-y-3 text-lg text-gray-300">
              <li><i class="fas fa-user text-indigo-500 ml-2"></i>רמי</li>
              <li><i class="fas fa-phone text-indigo-500 ml-2"></i><a class="hover:text-indigo-400" href="tel:0552632683">055‑263‑2683</a></li>
              <li><i class="fab fa-whatsapp text-indigo-500 ml-2"></i><a class="hover:text-indigo-400" target="_blank" rel="noopener" href="https://wa.me/972552632683">וואטסאפ</a></li>
              <li><i class="fas fa-envelope text-indigo-500 ml-2"></i><a class="hover:text-indigo-400" href="mailto:ehaleiameleh@gmail.com">ehaleiameleh@gmail.com</a></li>
              <li><i class="fas fa-map-marker-alt text-indigo-500 ml-2"></i>נחמן סירקין 26 נתניה</li>
            </ul>
          </div>
          <div class="bg-gray-900 p-7 rounded-lg shadow">
            <h3 class="text-xl font-semibold mb-4">שלחו הודעה</h3>
            <form action="#" method="POST" class="space-y-4" data-submit-handled="true">
              <input class="w-full p-3 bg-gray-700 rounded border border-gray-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-white" placeholder="שם מלא" required>
              <input type="email" class="w-full p-3 bg-gray-700 rounded border border-gray-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-white" placeholder="אימייל" required>
              <input type="tel" class="w-full p-3 bg-gray-700 rounded border border-gray-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-white" placeholder="טלפון">
              <textarea rows="5" class="w-full p-3 bg-gray-700 rounded border border-gray-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 text-white" placeholder="הודעה" required></textarea>
              <button class="btn-primary w-full">שלח</button>
            </form>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="py-8">
    <div class="wrap text-gray-400">
      <p class="mb-4">© 2025 טרצו בריצון. כל הזכויות שמורות.</p>
      <div class="flex justify-center space-x-6 space-x-reverse mb-4">
        <a class="hover:text-indigo-400" target="_blank" rel="noopener" href="https://www.facebook.com/?locale=he_IL" aria-label="פייסבוק"><i class="fab fa-facebook-f text-2xl"></i></a>
        <a class="hover:text-indigo-400" target="_blank" rel="noopener" href="https://www.tiktok.com/@user7570883353073?_t=ZS-8zHBloaGqAB&_r=1" aria-label="טיקטוק"><i class="fab fa-tiktok text-2xl"></i></a>
      </div>
      <nav class="flex justify-center space-x-4 space-x-reverse text-sm">
        <a href="#home" class="hover:text-indigo-400">ראשי</a>
        <a href="#about" class="hover:text-indigo-400">אודות</a>
        <a href="#services" class="hover:text-indigo-400">שירותים</a>
        <a href="#contact" class="hover:text-indigo-400">צור קשר</a>
      </nav>
    </div>
  </footer>

  <a href="https://wa.me/972552632683" target="_blank" class="whatsapp-bubble" aria-label="שלח הודעת וואטסאפ">
    <i class="fab fa-whatsapp"></i>
  </a>

  <div class="ai-chat-widget">
    <div id="ai-chat-window" class="ai-chat-window" aria-live="polite">
      <div id="ai-chat-header" class="ai-chat-header">בוט חכם - טרצו בריצון</div>
      <div id="ai-chat-messages" class="ai-chat-messages">
        <div class="ai-chat-message bot">שלום! איך אפשר לעזור היום?</div>
      </div>
      <form id="ai-chat-form" class="ai-chat-form">
        <input type="text" id="ai-chat-input" class="ai-chat-input" placeholder="כתבו הודעה..." autocomplete="off" />
        <button type="submit" class="ai-chat-send" aria-label="שלח">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"></line><polygon points="22 2 15 22 11 13 2 9 22 2"></polygon></svg>
        </button>
      </form>
    </div>
    <button id="ai-chat-trigger" class="ai-chat-trigger" aria-label="פתח צ'אט"><i class="fas fa-robot"></i></button>
  </div>

  <script>
    // מובייל תפריט
    const menuBtn=document.getElementById('menu-toggle');
    const mobileMenu=document.getElementById('mobile-menu');
    if(menuBtn && mobileMenu){
      menuBtn.addEventListener('click',()=> mobileMenu.classList.toggle('hidden'));
      document.addEventListener('click',e=>{ if(!mobileMenu.contains(e.target)&&!menuBtn.contains(e.target)) mobileMenu.classList.add('hidden'); });
    }

    // שליחת טופס → וואטסאפ
    document.querySelectorAll('form:not(#ai-chat-form)').forEach(form=>{
      if(!form.hasAttribute('data-submit-handled')){
        form.addEventListener('submit',e=>{
          e.preventDefault();
          let phone='055-263-2683'.replace(/[^0-9+]/g,'');
          if(phone.startsWith('0')) phone='972'+phone.substring(1); else if(phone.startsWith('+')) phone=phone.substring(1);
          const txt='שלום, הגעתי מהאתר ואשמח לפרטים.';
          window.open(`https://wa.me/${phone}?text=${encodeURIComponent(txt)}`,'_blank');
        });
        form.setAttribute('data-submit-handled','true');
      }
    });

    // ===== AI Chat (n8n webhook) =====
    const N8N_URL_TEST='https://n8n-service-how4.onrender.com/webhook-test/jhfuhgufkhlkuho8erhf757754jhldkbsjkbkfhkfggyt';
    const N8N_URL_PROD='https://n8n-service-how4.onrender.com/webhook/jhfuhgufkhlkuho8erhf757754jhldkbsjkbkfhkfggyt';
    const pageData={ mainName:'טרצו בריצון', contactName:'רמי', phone:'055-263-2683', email:'ehaleiameleh@gmail.com' };

    function cleanReply(data){
      if(!data) return 'לא התקבלה תשובה';
      if(typeof data==='string'){ try{ const p=JSON.parse(data); return p.message||p.output||data; }catch{ return data; } }
      return data.message||data.output||JSON.stringify(data);
    }

    async function sendTo(url, payload){ const res=await fetch(url, payload); if(!res.ok) throw new Error('HTTP '+res.status); return res.json(); }

    async function askBot(message, context={}){
      const qs = new URLSearchParams({ message });
      const headers = { 'Accept':'application/json' };
      const tries = [
        () => sendTo(`${N8N_URL_TEST}?${qs}`, { method:'GET', headers }),
        () => sendTo(`${N8N_URL_PROD}?${qs}`, { method:'GET', headers }),
        () => sendTo(N8N_URL_TEST, { method:'POST', headers:{...headers,'Content-Type':'application/json'}, body: JSON.stringify({ message, context }) }),
        () => sendTo(N8N_URL_PROD, { method:'POST', headers:{...headers,'Content-Type':'application/json'}, body: JSON.stringify({ message, context }) }),
      ];
      let last; for(const t of tries){ try{ return await t(); }catch(e){ last=e; } }
      throw last || new Error('No route');
    }

    (function(){
      const trigger=document.getElementById('ai-chat-trigger');
      const win=document.getElementById('ai-chat-window');
      const msgs=document.getElementById('ai-chat-messages');
      const form=document.getElementById('ai-chat-form');
      const input=document.getElementById('ai-chat-input');
      let first=true;

      const add=(who,text)=>{const el=document.createElement('div');el.className=`ai-chat-message ${who}`;el.textContent=text;msgs.appendChild(el);msgs.scrollTop=msgs.scrollHeight;};
      const typing=()=>{const d=document.createElement('div');d.className='ai-chat-message bot typing-indicator';d.innerHTML='<span></span><span></span><span></span>';msgs.appendChild(d);msgs.scrollTop=msgs.scrollHeight;};
      const untyping=()=>{msgs.querySelector('.typing-indicator')?.remove();};

      trigger?.addEventListener('click',()=>{
        win.classList.toggle('active');
        if(first && win.classList.contains('active')){
          first=false; add('bot',`שלום! הגעתם לבוט של ${pageData.mainName}. איך אפשר לעזור?`);
          askBot('init', pageData).catch(()=>{});
        }
      });

      form.addEventListener('submit', async (e)=>{
        e.preventDefault(); const q=input.value.trim(); if(!q) return; input.value='';
        add('user', q); typing();
        try{
          const data = await askBot(q, pageData);
          const reply = cleanReply(data);
          untyping(); add('bot', reply);
        }catch(err){
          console.error('BOT ERR', err);
          untyping(); add('bot', 'לא הצלחתי להבין את הבקשה.');
        }
      });
    })();
  </script>
</body>
</html>
