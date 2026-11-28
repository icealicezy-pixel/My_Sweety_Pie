# My_Sweety_Pie
For my big cat
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>For You ❤️ | Gatekeeper</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600&family=Quicksand:wght@500;700&display=swap');

    :root {
      --bg-color: #fdf6f0;
      --terminal-bg: #1e1e2e;
      --terminal-border: #313244;
      --accent-pink: #ff758f;
      --accent-soft: #ffb3c1;
      --text-light: #cdd6f4;
      --text-green: #a6e3a1;
      --text-red: #f38ba8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Quicksand', sans-serif;
      background-color: var(--bg-color);
      min-height: 100vh;
      overflow-x: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      color: #4a3f35;
    }

    /* ================= GATEKEEPER / LOCK SCREEN ================= */
    #gatekeeper {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at top, #fff5f7 0%, #f7e9df 100%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 100;
      transition: opacity 0.8s ease, transform 0.8s ease;
    }

    #gatekeeper.unlocked {
      opacity: 0;
      transform: translateY(-30px) scale(1.03);
      pointer-events: none;
    }

    /* Speech Bubble */
    .speech-bubble {
      background: #ffffff;
      border: 2px solid #5c3d2e;
      border-radius: 20px;
      padding: 10px 18px;
      font-weight: 700;
      font-size: 0.95rem;
      color: #5c3d2e;
      position: relative;
      margin-bottom: 10px;
      box-shadow: 0 6px 15px rgba(92, 61, 46, 0.1);
      animation: popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      transition: all 0.3s ease;
      text-align: center;
      max-width: 290px;
    }

    .speech-bubble::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      border-width: 10px 10px 0;
      border-style: solid;
      border-color: #5c3d2e transparent transparent;
    }

    .speech-bubble.angry-bubble {
      background: #ffe5ec;
      border-color: #d90429;
      color: #d90429;
    }

    .speech-bubble.angry-bubble::after {
      border-color: #d90429 transparent transparent;
    }

    /* Character SVG Container & Animations */
    .character-wrapper {
      width: 210px;
      height: 210px;
      margin-bottom: 12px;
      animation: idleFloat 3s ease-in-out infinite;
      transform-origin: bottom center;
    }

    .character-wrapper.angry-shake {
      animation: angryShake 0.45s ease-in-out;
    }

    /* Teddy Bear Hand Wave */
    #bear-wave-arm {
      transform-origin: 68px 132px;
      animation: waveHello 1.6s ease-in-out infinite;
    }

    /* Floating Hearts */
    .float-heart {
      animation: heartPulse 2s ease-in-out infinite;
      transform-origin: center;
    }

    /* Expression States */
    .state-angry {
      display: none;
    }

    .character-wrapper.is-angry .state-happy {
      display: none;
    }

    .character-wrapper.is-angry .state-angry {
      display: block;
    }

    .character-wrapper.is-angry #bear-wave-arm {
      animation: none;
      transform: rotate(15deg);
    }

    /* ================= TERMINAL BOX ================= */
    .terminal-box {
      width: 100%;
      max-width: 400px;
      background: var(--terminal-bg);
      border: 1px solid var(--terminal-border);
      border-radius: 14px;
      box-shadow: 0 18px 40px rgba(30, 30, 46, 0.22);
      overflow: hidden;
      font-family: 'Fira Code', monospace;
    }

    .terminal-header {
      background: #181825;
      padding: 10px 14px;
      display: flex;
      align-items: center;
      gap: 7px;
      border-bottom: 1px solid var(--terminal-border);
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
    }
    .dot.red { background: #f38ba8; }
    .dot.yellow { background: #f9e2af; }
    .dot.green { background: #a6e3a1; }

    .terminal-title {
      margin-left: auto;
      font-size: 0.75rem;
      color: #7f849c;
    }

    .terminal-body {
      padding: 20px;
      color: var(--text-light);
      font-size: 0.88rem;
      line-height: 1.6;
    }

    .cmd-line {
      color: #89b4fa;
      margin-bottom: 12px;
    }

    /* Click Here Button */
    #trigger-btn {
      width: 100%;
      background: rgba(255, 117, 143, 0.15);
      border: 1.5px dashed var(--accent-pink);
      color: var(--accent-soft);
      padding: 12px 14px;
      border-radius: 8px;
      font-family: 'Fira Code', monospace;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.25s ease;
      text-align: center;
    }

    #trigger-btn:hover {
      background: var(--accent-pink);
      color: #1e1e2e;
      border-style: solid;
      transform: translateY(-2px);
    }

    /* Input Area (Hidden until clicked, or slides open) */
    #keyword-section {
      max-height: 0;
      opacity: 0;
      overflow: hidden;
      transition: all 0.45s cubic-bezier(0.22, 1, 0.36, 1);
      margin-top: 0;
    }

    #keyword-section.open {
      max-height: 180px;
      opacity: 1;
      margin-top: 16px;
    }

    .prompt-label {
      display: block;
      font-size: 0.8rem;
      color: #a6adc8;
      margin-bottom: 8px;
    }

    .input-group {
      display: flex;
      gap: 8px;
    }

    #keyword-input {
      flex: 1;
      background: #11111b;
      border: 1.5px solid #45475a;
      border-radius: 8px;
      padding: 10px 12px;
      color: #ffffff;
      font-family: 'Fira Code', monospace;
      font-size: 0.9rem;
      outline: none;
      transition: border-color 0.2s;
    }

    #keyword-input:focus {
      border-color: var(--accent-pink);
    }

    #submit-btn {
      background: var(--accent-pink);
      color: #11111b;
      border: none;
      border-radius: 8px;
      padding: 0 16px;
      font-family: 'Fira Code', monospace;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.15s, background 0.2s;
    }

    #submit-btn:hover {
      background: #ff8fa3;
    }

    #submit-btn:active {
      transform: scale(0.96);
    }

    #status-msg {
      margin-top: 10px;
      font-size: 0.78rem;
      min-height: 18px;
    }

    .status-error { color: var(--text-red); }
    .status-success { color: var(--text-green); }

    /* ================= MAIN CONTENT PREVIEW ================= */
    #main-content {
      display: none;
      text-align: center;
      padding: 40px 24px;
      max-width: 600px;
      animation: popIn 0.8s ease forwards;
    }

    #main-content.visible {
      display: block;
    }

    #main-content h1 {
      font-size: 2rem;
      color: #d94e67;
      margin-bottom: 12px;
    }

    #main-content p {
      font-size: 1.05rem;
      line-height: 1.7;
      color: #5c4d44;
    }

    /* ================= KEYFRAMES ================= */
    @keyframes idleFloat {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-6px) rotate(1.5deg); }
    }

    @keyframes waveHello {
      0%, 100% { transform: rotate(0deg); }
      25% { transform: rotate(-18deg); }
      50% { transform: rotate(8deg); }
      75% { transform: rotate(-14deg); }
    }

    @keyframes heartPulse {
      0%, 100% { transform: scale(1); opacity: 0.9; }
      50% { transform: scale(1.18); opacity: 1; }
    }

    @keyframes angryShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px) rotate(-3deg); }
      40% { transform: translateX(10px) rotate(3deg); }
      60% { transform: translateX(-8px) rotate(-2deg); }
      80% { transform: translateX(8px) rotate(2deg); }
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.9); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body>

  <!-- GATEKEEPER / LOCK SCREEN -->
  <section id="gatekeeper">
    <!-- Balon Sapaan -->
    <div id="speech-bubble" class="speech-bubble">
      Haii! Selamat datang~ 👋✨
    </div>

    <!-- Karakter Chibi + Teddy Bear (SVG Animasi Interaktif) -->
    <div id="character" class="character-wrapper">
      <svg viewBox="0 0 240 220" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg">
        <!-- Sticker White Outline -->
        <g stroke="#ffffff" stroke-width="10" stroke-linejoin="round" fill="none">
          <circle cx="145" cy="105" r="56" />
          <circle cx="95" cy="95" r="24" />
          <circle cx="195" cy="95" r="24" />
          <circle cx="72" cy="145" r="36" />
          <rect x="102" y="135" width="76" height="55" rx="22" />
        </g>

        <!-- Floating Hearts (Happy State) -->
        <g class="state-happy">
          <path class="float-heart" d="M45 48 C45 42, 36 42, 36 49 C36 55, 45 61, 45 61 C45 61, 54 55, 54 49 C54 42, 45 42, 45 48 Z" fill="#ff8fa3" />
          <path class="float-heart" style="animation-delay: 0.6s" d="M62 26 C62 21, 55 21, 55 27 C55 32, 62 37, 62 37 C62 37, 69 32, 69 27 C69 21, 62 21, 62 26 Z" fill="#ffb3c1" />
        </g>

        <!-- Anger Vein Symbol (Angry State) -->
        <g class="state-angry" stroke="#e63946" stroke-width="3.5" stroke-linecap="round" fill="none">
          <path d="M182 36 Q188 44 196 42" />
          <path d="M198 48 Q190 50 188 58" />
          <path d="M174 44 Q182 48 180 56" />
          <path d="M176 34 Q176 42 168 42" />
        </g>

        <!-- Pigtails (Kuncir Dua) -->
        <circle cx="94" cy="94" r="23" fill="#4a3123" stroke="#2d1b12" stroke-width="3.5"/>
        <circle cx="196" cy="94" r="23" fill="#4a3123" stroke="#2d1b12" stroke-width="3.5"/>

        <!-- Hair Bows (Pita Cokelat) -->
        <path d="M102 64 L116 56 L114 72 Z" fill="#9c6644" stroke="#2d1b12" stroke-width="2.5"/>
        <path d="M188 64 L174 56 L176 72 Z" fill="#9c6644" stroke="#2d1b12" stroke-width="2.5"/>

        <!-- Main Hair Back -->
        <ellipse cx="145" cy="100" rx="54" ry="50" fill="#4a3123" stroke="#2d1b12" stroke-width="3.5"/>

        <!-- Girl Body / Sweater -->
        <path d="M106 146 Q145 136 184 146 L188 190 Q145 196 102 190 Z" fill="#7f4f24" stroke="#2d1b12" stroke-width="3.5"/>
        <!-- White Collar -->
        <path d="M128 142 Q145 154 162 142 L156 152 Q145 158 134 152 Z" fill="#ffffff" stroke="#2d1b12" stroke-width="2.5"/>

        <!-- Girl Face -->
        <ellipse cx="145" cy="108" rx="42" ry="36" fill="#ffe5d9" stroke="#2d1b12" stroke-width="3"/>

        <!-- Bangs (Poni) -->
        <path d="M102 102 Q105 64 145 64 Q185 64 188 102 Q176 92 166 102 Q155 90 145 102 Q135 90 124 102 Q112 92 102 102 Z" fill="#4a3123" stroke="#2d1b12" stroke-width="3"/>

        <!-- HAPPY FACE EXPRESSIONS -->
        <g class="state-happy">
          <!-- Blush -->
          <ellipse cx="118" cy="118" rx="7" ry="4" fill="#ff9ebb" opacity="0.75"/>
          <ellipse cx="172" cy="118" rx="7" ry="4" fill="#ff9ebb" opacity="0.75"/>
          <!-- Smiling Closed Eyes -->
          <path d="M118 110 Q125 102 132 110" fill="none" stroke="#2d1b12" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M158 110 Q165 102 172 110" fill="none" stroke="#2d1b12" stroke-width="3.5" stroke-linecap="round"/>
          <!-- Happy Mouth -->
          <path d="M139 121 Q145 129 151 121 Z" fill="#ff758f" stroke="#2d1b12" stroke-width="2.2"/>
        </g>

        <!-- ANGRY / NGAMBEK FACE EXPRESSIONS -->
        <g class="state-angry">
          <!-- Angry Red Flush -->
          <ellipse cx="118" cy="118" rx="8" ry="4.5" fill="#e63946" opacity="0.55"/>
          <ellipse cx="172" cy="118" rx="8" ry="4.5" fill="#e63946" opacity="0.55"/>
          <!-- Furrowed Eyebrows -->
          <path d="M117 101 L133 107" stroke="#2d1b12" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M173 101 L157 107" stroke="#2d1b12" stroke-width="3.5" stroke-linecap="round"/>
          <!-- Glaring Eyes -->
          <circle cx="125" cy="112" r="4" fill="#2d1b12"/>
          <circle cx="165" cy="112" r="4" fill="#2d1b12"/>
          <!-- Pouting / Wavy Angry Mouth -->
          <path d="M137 125 Q141 120 145 124 Q149 120 153 125" fill="none" stroke="#2d1b12" stroke-width="3" stroke-linecap="round"/>
        </g>

        <!-- TEDDY BEAR -->
        <g id="teddy-bear">
          <!-- Bear Ears -->
          <circle cx="48" cy="114" r="11" fill="#b07d56" stroke="#2d1b12" stroke-width="3"/>
          <circle cx="94" cy="114" r="11" fill="#b07d56" stroke="#2d1b12" stroke-width="3"/>
          <!-- Bear Body -->
          <ellipse cx="71" cy="168" rx="26" ry="24" fill="#b07d56" stroke="#2d1b12" stroke-width="3"/>
          <!-- Bear Waving Arm -->
          <ellipse id="bear-wave-arm" cx="96" cy="148" rx="12" ry="8" transform="rotate(-25 96 148)" fill="#b07d56" stroke="#2d1b12" stroke-width="3"/>
          <!-- Bear Head -->
          <ellipse cx="71" cy="136" rx="29" ry="24" fill="#b07d56" stroke="#2d1b12" stroke-width="3"/>
          <!-- Bear Muzzle -->
          <ellipse cx="71" cy="143" rx="10" ry="8" fill="#ede0d4"/>
          <!-- Bear Eyes & Nose -->
          <circle cx="59" cy="134" r="3" fill="#2d1b12"/>
          <circle cx="83" cy="134" r="3" fill="#2d1b12"/>
          <ellipse cx="71" cy="140" rx="3.5" ry="2.5" fill="#2d1b12"/>
          <path d="M67 145 Q71 148 75 145" fill="none" stroke="#2d1b12" stroke-width="2" stroke-linecap="round"/>
          <!-- Bear Pink Bowtie -->
          <path d="M71 160 L59 154 L59 166 Z" fill="#ff8fa3" stroke="#2d1b12" stroke-width="2"/>
          <path d="M71 160 L83 154 L83 166 Z" fill="#ff8fa3" stroke="#2d1b12" stroke-width="2"/>
          <circle cx="71" cy="160" r="3.5" fill="#ff4d6d" stroke="#2d1b12" stroke-width="1.8"/>
        </g>

        <!-- Girl Hugging Hand -->
        <ellipse cx="104" cy="168" rx="11" ry="9" fill="#ffe5d9" stroke="#2d1b12" stroke-width="3"/>
      </svg>
    </div>

    <!-- TERMINAL GATEKEEPER -->
    <div class="terminal-box">
      <div class="terminal-header">
        <span class="dot red"></span>
        <span class="dot yellow"></span>
        <span class="dot green"></span>
        <span class="terminal-title">heart_gatekeeper.sh</span>
      </div>

      <div class="terminal-body">
        <div class="cmd-line">$ ./access --verify-love</div>

        <!-- Tombol Utama Sesuai Permintaan -->
        <button id="trigger-btn" type="button">
          Click here, but call me first ✨
        </button>

        <!-- Kolom Kata Kunci di Bawahnya -->
        <div id="keyword-section">
          <label for="keyword-input" class="prompt-label">
            &gt; Panggil aku apa dulu? (masukkan kata kunci):
          </label>
          <div class="input-group">
            <input
              type="text"
              id="keyword-input"
              placeholder="Ketik panggilan sayang..."
              autocomplete="off"
            />
            <button id="submit-btn" type="button">Enter</button>
          </div>
          <div id="status-msg"></div>
        </div>
      </div>
    </div>
  </section>

  <!-- HALAMAN UTAMA (TERBUKA SETELAH KATA KUNCI BENAR) -->
  <main id="main-content">
    <h1>Yay, berhasil masuk! 💖</h1>
    <p>
      Halo, <strong>baby</strong>! Ini baru tahap awal dari website spesial yang aku coding khusus buat kamu.
      Nanti di bawah sini bakal ada timeline kenangan dan mini-game seru buat kamu mainkan!
    </p>
  </main>

  <script>
    const triggerBtn = document.getElementById('trigger-btn');
    const keywordSection = document.getElementById('keyword-section');
    const keywordInput = document.getElementById('keyword-input');
    const submitBtn = document.getElementById('submit-btn');
    const statusMsg = document.getElementById('status-msg');
    const character = document.getElementById('character');
    const speechBubble = document.getElementById('speech-bubble');
    const gatekeeper = document.getElementById('gatekeeper');
    const mainContent = document.getElementById('main-content');

    const SECRET_KEYWORD = 'baby';
    let wrongAttempts = 0;

    // 1. Buka kolom kata kunci saat tombol "Click here, but call me first" diklik
    triggerBtn.addEventListener('click', () => {
      keywordSection.classList.add('open');
      speechBubble.textContent = 'Ayo panggil aku dulu baru boleh masuk~ 🥰';
      speechBubble.classList.remove('angry-bubble');
      character.classList.remove('is-angry');
      setTimeout(() => keywordInput.focus(), 250);
    });

    // 2. Fungsi validasi kata kunci
    function checkKeyword() {
      const userAnswer = keywordInput.value.trim().toLowerCase();

      if (!userAnswer) {
        statusMsg.textContent = '⚠️ Isi dulu dong panggilannya!';
        statusMsg.className = 'status-error';
        return;
      }

      if (userAnswer === SECRET_KEYWORD) {
        // JAWABAN BENAR
        character.classList.remove('is-angry');
        speechBubble.classList.remove('angry-bubble');
        speechBubble.textContent = 'Hehe iyaa baby! Silakan masuk~ 💕✨';
        statusMsg.textContent = '✔ Access granted! Membuka halaman...';
        statusMsg.className = 'status-success';

        setTimeout(() => {
          gatekeeper.classList.add('unlocked');
          mainContent.classList.add('visible');
        }, 1100);
      } else {
        // JAWABAN SALAH -> KARAKTER NGAMBEK / MARAH
        wrongAttempts++;
        character.classList.add('is-angry');
        speechBubble.classList.add('angry-bubble');

        // Restart animasi getar (shake) tiap kali salah
        character.classList.remove('angry-shake');
        void character.offsetWidth; // trigger reflow
        character.classList.add('angry-shake');

        const angryQuotes = [
          'Hmph! Salah! Masa lupa manggil apa?! 😤💢',
          'Kok gitu sih manggilnya?! Ngambek ah! 😠',
          'Bukan ituu! Clue-nya 4 huruf, depannya B! 😤'
        ];

        speechBubble.textContent = angryQuotes[(wrongAttempts - 1) % angryQuotes.length];
        statusMsg.textContent = `✖ Access denied ("${keywordInput.value}" bukan panggilan yang benar).`;
        statusMsg.className = 'status-error';
        keywordInput.value = '';
        keywordInput.focus();
      }
    }

    submitBtn.addEventListener('click', checkKeyword);

    keywordInput.addEventListener('keydown', (e) => {
      if (e.key === 'Enter') {
        checkKeyword();
      }
    });
  </script>
</body>
</html>
