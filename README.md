# SOS-Sucre<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>SOS Sucre -> Jeux & Sport</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; -webkit-tap-highlight-color: transparent; user-select: none; }
    body {
      margin: 0; padding: 16px; background: #0f172a; color: #f8fafc;
      display: flex; flex-direction: column; align-items: center; justify-content: space-between;
      min-height: 100vh; text-align: center;
    }
    .header { width: 100%; max-width: 400px; display: flex; justify-content: space-between; align-items: center; background: #1e293b; padding: 12px 18px; border-radius: 16px; }
    .stat { text-align: left; }
    .stat-label { font-size: 0.75rem; color: #94a3b8; text-transform: uppercase; }
    .stat-val { font-size: 1.3rem; font-weight: 800; color: #4ade80; }
    .niveau-badge { background: #3b82f6; color: white; padding: 6px 12px; border-radius: 20px; font-size: 0.8rem; font-weight: bold; }

    .main-zone { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; width: 100%; gap: 16px; margin: 12px 0; }
    .btn-sos {
      background: linear-gradient(135deg, #ef4444, #dc2626); color: white; border: none; border-radius: 50%;
      width: 170px; height: 170px; font-size: 1.25rem; font-weight: 900; line-height: 1.3;
      cursor: pointer; box-shadow: 0 15px 35px rgba(239, 68, 68, 0.4);
    }
    .btn-sos:active { transform: scale(0.93); }

    .section-box { width: 100%; max-width: 360px; }
    .section-titre { font-size: 0.8rem; color: #94a3b8; margin-bottom: 6px; font-weight: 600; text-transform: uppercase; }
    .grid-btns { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .btn-mode {
      border: none; padding: 12px 8px; border-radius: 14px; font-size: 0.9rem; font-weight: 700;
      color: white; cursor: pointer; display: flex; flex-direction: column; align-items: center; gap: 4px;
    }
    .btn-mode:active { transform: scale(0.96); }
    .bg-marche { background: #0284c7; }
    .bg-jeu1 { background: #8b5cf6; }
    .bg-jeu2 { background: #d97706; }
    .bg-jeu3 { background: #ec4899; }
    .bg-jeu4 { background: #10b981; }
    .bg-jeu5 { background: #6366f1; grid-column: span 2; }

    .card {
      display: none; background: #1e293b; padding: 22px 18px; border-radius: 24px;
      width: 100%; max-width: 360px; box-shadow: 0 20px 40px rgba(0,0,0,0.4); border: 1px solid #334155;
    }
    .defi-tag { color: #38bdf8; font-size: 0.85rem; font-weight: 700; text-transform: uppercase; }
    .defi-titre { font-size: 1.35rem; font-weight: 800; margin: 12px 0; color: #facc15; min-height: 3.2rem; display: flex; align-items: center; justify-content: center; }
    .timer { font-size: 3rem; font-weight: 800; margin: 10px 0; font-variant-numeric: tabular-nums; }
    .timer.fini { color: #4ade80; }

    .btn-cible {
      background: #f43f5e; color: white; border: none; border-radius: 50%; width: 120px; height: 120px;
      font-size: 2.5rem; margin: 8px auto; cursor: pointer; box-shadow: 0 8px 20px rgba(244, 63, 94, 0.4);
    }
    .btn-cible:active { transform: scale(0.88); }

    .quiz-btns { display: flex; flex-direction: column; gap: 8px; margin-top: 10px; }
    .btn-quiz { background: #334155; color: white; border: 1px solid #475569; padding: 12px; border-radius: 12px; font-size: 0.95rem; font-weight: 600; cursor: pointer; }
    .btn-quiz:active { background: #475569; }

    .cercle-resp {
      width: 110px; height: 110px; border-radius: 50%; background: rgba(56, 189, 248, 0.2);
      border: 4px solid #38bdf8; margin: 15px auto; display: flex; align-items: center; justify-content: center;
      font-weight: bold; font-size: 1rem; transition: transform 4s ease-in-out;
    }

    .btn-valider {
      background: #22c55e; color: #052e16; border: none; padding: 14px;
      border-radius: 14px; font-size: 1.1rem; font-weight: 800; width: 100%; cursor: pointer; margin-top: 10px;
    }
    .btn-autre {
      background: transparent; color: #94a3b8; border: none; margin-top: 12px;
      font-size: 0.9rem; text-decoration: underline; cursor: pointer;
    }
  </style>
</head>
<body>

  <div class="header">
    <div class="stat">
      <div class="stat-label">Envies vaincues</div>
      <div class="stat-val" id="compteur">0</div>
    </div>
    <div class="niveau-badge" id="niveau">Niveau 1 : Débutant</div>
  </div>

  <div class="main-zone">
    <div id="accueilZone" style="display: flex; flex-direction: column; align-items: center; gap: 14px; width: 100%;">
      <button class="btn-sos" onclick="lancerDefi()">
        J'AI ENVIE<br>DE SUCRE !
      </button>

      <div class="section-box">
        <div class="section-titre">Mode Marche</div>
        <div class="grid-btns">
          <button class="btn-mode bg-marche" onclick="lancerMarche(5)">🚶 Marche 5 min</button>
          <button class="btn-mode bg-marche" onclick="lancerMarche(10)">🚶‍♂️ Marche 10 min</button>
        </div>
      </div>

      <div class="section-box">
        <div class="section-titre">Mini-Jeux Anti-Fringale</div>
        <div class="grid-btns">
          <button class="btn-mode bg-jeu1" onclick="lancerRoulette()">🎰 Roulette Sport</button>
          <button class="btn-mode bg-jeu2" onclick="lancerChasse()">🎨 Marche Couleurs</button>
          <button class="btn-mode bg-jeu3" onclick="lancerSmashSucre()">🍬 Écrase le Sucre</button>
          <button class="btn-mode bg-jeu4" onclick="lancerQuiz()">🧠 Quiz Sucre</button>
          <button class="btn-mode bg-jeu5" onclick="lancerRespiration()">🌬️ Calme Stress (1 min)</button>
        </div>
      </div>
    </div>

    <div class="card" id="carteDefi">
      <div class="defi-tag" id="tagDefi">Défi</div>
      <div class="defi-titre" id="texteDefi">20 Squats</div>

      <div id="zoneJeuInteractif" style="display:none;">
        <button class="btn-cible" id="btnCible" onclick="taperSucre()">🍩</button>
        <div style="font-weight:bold; color:#38bdf8;">Score : <span id="scoreSmash">0</span></div>
      </div>

      <div id="zoneQuiz" class="quiz-btns" style="display:none;"></div>

      <div id="zoneResp" style="display:none;">
        <div class="cercle-resp" id="cercleResp">Inspire...</div>
      </div>

      <div class="timer" id="chrono">01:00</div>
      <button class="btn-valider" id="btnValider" onclick="validerDefi()">C'est fait ! 💪</button>
      <button class="btn-autre" onclick="annulerDefi()">Retour à l'accueil</button>
    </div>
  </div>

  <script>
    const defis = [
      { nom: "20 Squats", temps: 60 },
      { nom: "30 sec de Gainage", temps: 30 },
      { nom: "15 Pompes", temps: 60 },
      { nom: "30 Jumping Jacks", temps: 45 },
      { nom: "45 sec de Chaise au mur", temps: 45 },
      { nom: "20 Montées de genoux", temps: 40 },
      { nom: "20 Fentes alternées", temps: 60 }
    ];

    const couleurs = [
      { nom: "ROUGE", emoji: "🔴" },
      { nom: "BLEU", emoji: "🔵" },
      { nom: "VERT", emoji: "🟢" },
      { nom: "JAUNE", emoji: "🟡" }
    ];

    const questionsQuiz = [
      {
        q: "Combien de morceaux de sucre contient une canette de soda (33cl) ?",
        choix: ["3 morceaux", "7 morceaux", "12 morceaux"],
        bonne: 1,
        gage: "Fais 15 Squats pour éliminer ce soda !"
      },
      {
        q: "Combien de temps dure une vraie envie de sucre si on ne cède pas ?",
        choix: ["3 à 5 minutes", "1 heure", "Toute la soirée"],
        bonne: 0,
        gage: "Tiens 30 sec en gainage, la vague va passer !"
      },
      {
        q: "Quelle action réduit le pic de sucre juste après un repas ?",
        choix: ["S'allonger 10 min", "Marcher 10 min", "Boire un jus d'orange"],
        bonne: 1,
        gage: "Va marcher 5 minutes dès maintenant !"
      }
    ];

    let victoires = parseInt(localStorage.getItem('victoiresSucre')) || 0;
    let intervalle;
    let intervalleResp;
    let scoreJeu = 0;
    majAffichageStats();

    function majAffichageStats() {
      document.getElementById('compteur').innerText = victoires;
      let niv = "Niveau 1 : Débutant";
      if (victoires >= 5) niv = "Niveau 2 : Résistant";
      if (victoires >= 15) niv = "Niveau 3 : Guerrier";
      if (victoires >= 30) niv = "Niveau 4 : Maître du Sucre";
      document.getElementById('niveau').innerText = niv;
    }

    function jouerBip() {
      if (navigator.vibrate) navigator.vibrate([300, 100, 300]);
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(520, ctx.currentTime);
        osc.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.3);
      } catch (e) {}
    }

    function preparerEcran(tag, titre) {
      clearInterval(intervalle);
      clearInterval(intervalleResp);
      document.getElementById('accueilZone').style.display = 'none';
      document.getElementById('carteDefi').style.display = 'block';
      document.getElementById('zoneJeuInteractif').style.display = 'none';
      document.getElementById('zoneQuiz').style.display = 'none';
      document.getElementById('zoneResp').style.display = 'none';
      document.getElementById('chrono').style.display = 'block';
      document.getElementById('btnValider').style.display = 'block';
      document.getElementById('tagDefi').innerText = tag;
      document.getElementById('texteDefi').innerText = titre;
      document.getElementById('chrono').classList.remove('fini');
    }

    function lancerDefi() {
      const defi = defis[Math.floor(Math.random() * defis.length)];
      preparerEcran("Défi Express", defi.nom);
      demarrerChrono(defi.temps);
    }

    function lancerMarche(minutes) {
