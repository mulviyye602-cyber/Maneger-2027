# Maneger-2027
It's A Maneger Game You Can Transfer And Playing Game Thanks For Playing My Game
<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mini Futbol Menecer — 6 Komandalı Versiya</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --panel-2: #0b1220;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #22c55e;
      --accent-2: #38bdf8;
      --danger: #ef4444;
      --border: #334155;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      padding: 20px;
    }
    .wrap { max-width: 1180px; margin: 0 auto; display: grid; gap: 16px; }
    header {
      display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center;
      background: var(--panel); padding: 14px 18px; border-radius: 12px; border: 1px solid var(--border);
    }
    h1 { margin: 0; font-size: 1.25rem; }
    .controls { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    button, select {
      background: var(--panel-2); color: var(--text); border: 1px solid var(--border);
      padding: 8px 12px; border-radius: 8px; cursor: pointer; font-size: 0.9rem;
    }
    button.primary { background: var(--accent); color: #052e16; font-weight: 700; border: none; }
    button.danger { background: rgba(239, 68, 68, 0.16); color: #fca5a5; border: 1px solid rgba(239, 68, 68, 0.4); padding: 5px 10px; font-size: 0.82rem; }
    button.buy { background: rgba(56, 189, 248, 0.16); color: #7dd3fc; border: 1px solid rgba(56, 189, 248, 0.4); padding: 5px 10px; font-size: 0.82rem; }
    button:hover { filter: brightness(1.1); }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); gap: 16px; }
    .card {
      background: var(--panel); border: 1px solid var(--border); border-radius: 12px; padding: 14px;
    }
    .card h2 { margin: 0 0 10px; font-size: 1rem; color: var(--accent-2); }
    table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
    th, td { padding: 7px 6px; border-bottom: 1px solid var(--border); text-align: left; }
    th { color: var(--muted); font-weight: 600; }
    .badge {
      display: inline-block; padding: 2px 7px; border-radius: 999px; font-size: 0.72rem;
      background: rgba(56, 189, 248, 0.15); color: var(--accent-2);
    }
    .log {
      max-height: 250px; overflow-y: auto; display: flex; flex-direction: column; gap: 6px;
      font-size: 0.85rem;
    }
    .log-item { background: var(--panel-2); padding: 8px 10px; border-radius: 8px; border: 1px solid var(--border); }
    .muted { color: var(--muted); font-size: 0.84rem; }
    .mine { color: var(--accent); font-weight: 700; }
    .fixtures { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 10px; }
    .fixture-pill {
      background: var(--panel-2); border: 1px solid var(--border); border-radius: 8px;
      padding: 6px 10px; font-size: 0.82rem;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>⚽ Mini Futbol Menecer — 6 Komanda</h1>
        <div class="muted" id="statusBar">Tur: 0 | Büdcə: 0M€</div>
      </div>
      <div class="controls">
        <label class="muted" for="teamSelect">Komandan:</label>
        <select id="teamSelect"></select>
        <button class="primary" id="playRoundBtn">Növbəti Turu Oyna</button>
        <button id="resetBtn">Sıfırla</button>
      </div>
    </header>

    <section class="card">
      <h2>Növbəti Turun Püşkü</h2>
      <div class="fixtures" id="nextFixtures"></div>
    </section>

    <div class="grid">
      <section class="card">
        <h2>Turnir Cədvəli</h2>
        <table>
          <thead>
            <tr><th>#</th><th>Komanda</th><th>O</th><th>Q</th><th>H</th><th>M</th><th>TF</th><th>X</th></tr>
          </thead>
          <tbody id="standingsBody"></tbody>
        </table>
      </section>

      <section class="card">
        <h2>Qol və Assist Cədvəli</h2>
        <table>
          <thead>
            <tr><th>Oyunçu</th><th>Komanda</th><th>Qol</th><th>Assist</th></tr>
          </thead>
          <tbody id="statsBody"></tbody>
        </table>
      </section>
    </div>

    <div class="grid">
      <section class="card">
        <h2>Mənim Heyətim (Satış — 85% qiymət)</h2>
        <table>
          <thead>
            <tr><th>Ad</th><th>Reytinq</th><th>Q/A</th><th>Satış</th><th></th></tr>
          </thead>
          <tbody id="mySquadBody"></tbody>
        </table>
      </section>

      <section class="card">
        <h2>Transfer Bazarı (Alış)</h2>
        <table>
          <thead>
            <tr><th>Ad</th><th>Reytinq</th><th>Qiymət</th><th></th></tr>
          </thead>
          <tbody id="marketBody"></tbody>
        </table>
      </section>
    </div>

    <section class="card">
      <h2>Matç və Transfer Hesabatları</h2>
      <div class="log" id="logBox"></div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "mini_fm_6teams_v1";

    // 6 komanda üçün dairəvi (Round-Robin) 5 turluq püşk generatoru
    function generateRoundRobin(teamIds) {
      const ids = [...teamIds];
      const n = ids.length;
      const rounds = [];
      for (let r = 0; r < n - 1; r++) {
        const matches = [];
        for (let i = 0; i < n / 2; i++) {
          const home = ids[i];
          const away = ids[n - 1 - i];
          matches.push(r % 2 === 0 ? [home, away] : [away, home]);
        }
        rounds.push(matches);
        // Birinci komandanı sabit saxlayıb digərlərini fırlat
        ids.splice(1, 0, ids.pop());
      }
      return rounds;
    }

    const initialState = () => {
      const teams = [
        { id: "t1", name: "Xocəsən FK", rating: 78, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 },
        { id: "t2", name: "Bakı United", rating: 81, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 },
        { id: "t3", name: "Gəncə City", rating: 76, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 },
        { id: "t4", name: "Şəki Lions", rating: 74, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 },
        { id: "t5", name: "Sumqayıt SC", rating: 77, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 },
        { id: "t6", name: "Quba Rovers", rating: 73, p: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 }
      ];
      return {
        round: 0,
        userTeamId: "t1",
        budget: 45,
        teams,
        schedule: generateRoundRobin(teams.map(t => t.id)),
        players: [
          { id: "p1", name: "Murad Əliyev", teamId: "t1", rating: 80, goals: 0, assists: 0, price: 18 },
          { id: "p2", name: "Rəşad Məmmədov", teamId: "t1", rating: 77, goals: 0, assists: 0, price: 14 },
          { id: "p3", name: "Fərid Kərimov", teamId: "t1", rating: 75, goals: 0, assists: 0, price: 11 },
          { id: "p4", name: "Lucas Silva", teamId: "t2", rating: 84, goals: 0, assists: 0, price: 28 },
          { id: "p5", name: "Tural Həsənov", teamId: "t2", rating: 80, goals: 0, assists: 0, price: 20 },
          { id: "p6", name: "Elvin Quliyev", teamId: "t3", rating: 78, goals: 0, assists: 0, price: 16 },
          { id: "p7", name: "Orxan Babayev", teamId: "t3", rating: 75, goals: 0, assists: 0, price: 12 },
          { id: "p8", name: "Kənan Nəsibov", teamId: "t4", rating: 76, goals: 0, assists: 0, price: 13 },
          { id: "p9", name: "Samir Vəliyev", teamId: "t5", rating: 79, goals: 0, assists: 0, price: 17 },
          { id: "p10", name: "Nurlan Rzayev", teamId: "t6", rating: 74, goals: 0, assists: 0, price: 10 }
        ],
        logs: []
      };
    };

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : initialState();
      } catch {
        return initialState();
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function getTeam(id) {
      return state.teams.find(t => t.id === id);
    }

    function getNextRoundPairings() {
      const idx = state.round % state.schedule.length;
      const cycle = Math.floor(state.round / state.schedule.length);
      return state.schedule[idx].map(([h, a]) => cycle % 2 === 1 ? [a, h] : [h, a]);
    }

    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function pickPlayer(teamId) {
      const pool = state.players.filter(p => p.teamId === teamId);
      if (!pool.length) return null;
      return pool[randInt(0, pool.length - 1)];
    }

    function simulateMatch(home, away) {
      const diff = (home.rating - away.rating) / 12;
      const homeGoals = Math.max(0, Math.round(randInt(0, 3) + diff * 0.6));
      const awayGoals = Math.max(0, Math.round(randInt(0, 3) - diff * 0.6));

      home.p++; away.p++;
      home.gf += homeGoals; home.ga += awayGoals;
      away.gf += awayGoals; away.ga += homeGoals;

      if (homeGoals > awayGoals) { home.w++; away.l++; home.pts += 3; }
      else if (awayGoals > homeGoals) { away.w++; home.l++; away.pts += 3; }
      else { home.d++; away.d++; home.pts += 1; away.pts += 1; }

      const scorers = [];
      const assignGoals = (team, count) => {
        for (let i = 0; i < count; i++) {
          const scorer = pickPlayer(team.id);
          if (!scorer) continue;
          scorer.goals++;
          const others = state.players.filter(p => p.teamId === team.id && p.id !== scorer.id);
          let astText = "";
          if (others.length && Math.random() < 0.7) {
            const ast = others[randInt(0, others.length - 1)];
            ast.assists++;
            astText = ` (ast. ${ast.name})`;
          }
          scorers.push(`${scorer.name}${astText}`);
        }
      };

      assignGoals(home, homeGoals);
      assignGoals(away, awayGoals);

      const detail = scorers.length ? ` — Qollar: ${scorers.join(", ")}` : "";
      return `Tur ${state.round}: ${home.name} ${homeGoals} - ${awayGoals} ${away.name}${detail}`;
    }

    function playRound() {
      const pairings = getNextRound
