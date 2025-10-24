<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Mesin Prediksi 2 Digit - Pola A–T (dengan tabel Hit/Miss)</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f9f9f9; }
    textarea { width: 100%; height: 150px; margin-bottom: 10px; padding:8px; font-family:monospace; }
    .buttons { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 8px; }
    button { padding: 8px 10px; cursor: pointer; border-radius: 6px; border: 1px solid #ccc; background: white; }
    button:hover { background: #eee; }
    .result-box { width: 100%; min-height: 80px; margin-top: 10px; background: #fff; border: 1px solid #ccc; padding: 8px; overflow:auto; white-space: pre-wrap; word-wrap: break-word; font-family: monospace; }
    .top { font-weight: bold; color: #d9534f; }
    h2, h3 { margin-top: 20px; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 14px; }
    th, td { border: 1px solid #ccc; padding: 5px; text-align: center; }
    th { background: #f0f0f0; }
    .hit { color: green; font-weight: bold; }
    .miss { color: red; font-weight: bold; }
    #resultGlobal { background: #f7fff7; }
    #comboBox { background: #fff7f7; }
    .meta { margin-top:8px; font-size:13px; color:#333; }
  </style>
</head>
<body>

<h2>Mesin Prediksi 2 Digit - Pola A–T</h2>

<textarea id="historyBox" placeholder="Masukkan histori angka 4 digit, pisahkan dengan spasi, koma, atau baris baru..."></textarea>

<div class="buttons" id="patternButtons">
  <!-- 20 tombol pola -->
  <button onclick="predict('A')">A</button>
  <button onclick="predict('B')">B</button>
  <button onclick="predict('C')">C</button>
  <button onclick="predict('D')">D</button>
  <button onclick="predict('E')">E</button>
  <button onclick="predict('F')">F</button>
  <button onclick="predict('G')">G</button>
  <button onclick="predict('H')">H</button>
  <button onclick="predict('I')">I</button>
  <button onclick="predict('J')">J</button>
  <button onclick="predict('K')">K</button>
  <button onclick="predict('L')">L</button>
  <button onclick="predict('M')">M</button>
  <button onclick="predict('N')">N</button>
  <button onclick="predict('O')">O</button>
  <button onclick="predict('P')">P</button>
  <button onclick="predict('Q')">Q</button>
  <button onclick="predict('R')">R</button>
  <button onclick="predict('S')">S</button>
  <button onclick="predict('T')">T</button>
  <button onclick="showCombo()">Kombinasi</button>
  <button onclick="resetAll()">Reset</button>
</div>

<h3>Hasil Prediksi Global (10 angka 2-digit)</h3>
<div id="resultGlobal" class="result-box"></div>
<div class="meta" id="globalMeta"></div>
<button onclick="copyResult('resultGlobal')">Salin Hasil</button>

<h3>Akurasi & Tabel Pengujian (100 histori terakhir — per pola aktif)</h3>
<div id="accuracyBox" class="result-box small">(Akurasi akan tampil setelah kamu tekan tombol pola)</div>
<div id="testTableBox" class="result-box"></div>

<h3>2 Pola Terbaik (Kombinasi)</h3>
<div id="comboBox" class="result-box"></div>
<button onclick="copyResult('comboBox')">Salin Kombinasi</button>

<script>
  function resetAll() {
    document.getElementById('historyBox').value = '';
    document.getElementById('resultGlobal').textContent = '';
    document.getElementById('comboBox').textContent = '';
    document.getElementById('accuracyBox').textContent = '(Akurasi akan tampil setelah kamu tekan tombol pola)';
    document.getElementById('testTableBox').textContent = '';
  }

  function cleanInput(raw) {
    return raw.split(/[^0-9]+/).map(x => x.trim()).filter(x => /^\d{4}$/.test(x));
  }

  // ambil dua digit terakhir dengan leading zero
  function to2DFrom3Str(s3) {
    // s3 expected like '123' or '07' etc. we take last 2 chars and pad.
    const last2 = s3.slice(-2);
    return last2.padStart(2,'0');
  }

  function to2DFrom4Str(s4) {
    return s4.slice(-2).padStart(2,'0'); // for next's last2
  }

  function valid2D(n) {
    return /^\d{2}$/.test(n);
  }

  // generate 3-digit like previous 3D logic then convert to 2-digit by taking last2
  function generatePredictions2D(numbers, pola) {
    let results3 = [];
    for (let num of numbers) {
      let d = num.split('').map(n => parseInt(n));
      let r3 = '000';
      switch (pola) {
        case 'A':
          r3 = ((d[0]+d[1]+d[2]+d[3]) % 1000).toString().padStart(3,'0');
          break;
        case 'B':
          r3 = ((d[0]*d[1] + d[2]*d[3]) % 1000).toString().padStart(3,'0');
          break;
        case 'C':
          r3 = ((Math.abs(d[0]-d[3])*10 + (d[1]+d[2])) % 1000).toString().padStart(3,'0');
          break;
        case 'D':
          r3 = ((d[0]+d[2])*(d[1]+d[3]) % 1000).toString().padStart(3,'0');
          break;
        case 'E':
          r3 = ((d[3]*11 + d[2]*7 + d[0]) % 1000).toString().padStart(3,'0');
          break;
        case 'F':
          r3 = ((d[0]*2 + d[1]*3 + d[2]*4 + d[3]) % 1000).toString().padStart(3,'0');
          break;
        case 'G':
          r3 = ((d[0]+d[1]*2+d[2]*3+d[3]*4) % 1000).toString().padStart(3,'0');
          break;
        case 'H':
          r3 = ((d[0]*d[3]+d[1]+d[2]) % 1000).toString().padStart(3,'0');
          break;
        case 'I':
          r3 = ((d[0]*4 + d[1]*2 + d[2] + d[3]*3) % 1000).toString().padStart(3,'0');
          break;
        case 'J':
          r3 = ((Math.abs(d[0]-d[1])*10 + Math.abs(d[2]-d[3])) % 1000).toString().padStart(3,'0');
          break;
        case 'K':
          r3 = ((d[0]+d[1]+d[2]*2+d[3]*3) % 1000).toString().padStart(3,'0');
          break;
        case 'L':
          r3 = ((d[3]+d[2]*2+d[1]*3+d[0]*4) % 1000).toString().padStart(3,'0');
          break;
        case 'M':
          r3 = ((d[0]+d[2]*5+d[1]*4+d[3]) % 1000).toString().padStart(3,'0');
          break;
        case 'N':
          r3 = (((9-d[0])*10 + (9-d[3])) % 1000).toString().padStart(3,'0');
          break;
        case 'O':
          r3 = ((d[0]+d[2]-d[1]+d[3]+100) % 1000).toString().padStart(3,'0');
          break;
        case 'P':
          r3 = ((d[1]-d[0]+d[2]-d[3]+40) % 1000).toString().padStart(3,'0');
          break;
        case 'Q':
          r3 = ((d[0]*1 + d[1]*2 + d[2]*3 + d[3]*4) % 1000).toString().padStart(3,'0');
          break;
        case 'R':
          r3 = ((((9-d[0]) + (d[3]+1)) ) % 1000).toString().padStart(3,'0');
          break;
        case 'S':
          r3 = ((d[0]+d[3]+d[1]+d[2]) % 1000).toString().padStart(3,'0');
          break;
        case 'T':
          r3 = ((d[0]*d[1]+d[2]+d[3]) % 1000).toString().padStart(3,'0');
          break;
        default:
          r3 = '000';
      }
      results3.push(r3);
    }

    // convert 3-digit results to 2-digit by taking last 2 chars, keep unique, limit 10
    const two = [...new Set(results3.map(s3 => to2DFrom3Str(s3)).filter(valid2D))];
    // if less than 10, add deterministic variants (offset based on pola code) until 10
    let out = two.slice(0,10);
    if (out.length < 10) {
      const offset = (pola.charCodeAt(0) - 65) + 1; // 1..20
      let i = 0;
      while (out.length < 10 && i < 1000) {
        const candNum = (parseInt(out[i % (out.length||1)] || '00') + offset * (i+1)) % 100;
        const cand = String(candNum).padStart(2,'0');
        if (!out.includes(cand)) out.push(cand);
        i++;
      }
    }
    return out.slice(0,10);
  }

  // Calculate accuracy & table for last 100 history entries
  function calculateAccuracy2D(numbers, pola) {
    // returns { summary, tableHtml }
    if (numbers.length < 2) {
      return { summary: "Histori terlalu sedikit untuk evaluasi.", tableHtml: "" };
    }
    const testRange = numbers.slice(-100);
    let hits = 0, misses = 0;
    const rows = [];
    // For each i predict from subset up to that point, compare to next's last2
    for (let i = 0; i < testRange.length - 1; i++) {
      const posFromEnd = testRange.length - 1 - i;
      const subsetEnd = numbers.length - posFromEnd;
      const subset = numbers.slice(0, subsetEnd);
      const next = testRange[i+1];
      const nextLast2 = to2DFrom4Str(next);
      const preds = generatePredictions2D(subset, pola);
      const hit = preds.includes(nextLast2);
      if (hit) { hits++; rows.push(`<tr><td>${nextLast2}</td><td class="hit">Hit</td></tr>`); }
      else { misses++; rows.push(`<tr><td>${nextLast2}</td><td class="miss">Miss</td></tr>`); }
    }
    const acc = ((hits / (hits + misses)) * 100).toFixed(2);
    const summary = `Global: Hit ${hits}, Miss ${misses}, Akurasi ${acc}% (pola ${pola})`;
    const tableHtml = `<table><tr><th>Next (last2)</th><th>Result</th></tr>${rows.join('')}</table>`;
    return { summary, tableHtml };
  }

  // evaluate patterns quickly for combination ranking
  function evaluatePatterns(numbers) {
    const patterns = 'ABCDEFGHIJKLMNOPQRST'.split('');
    const results = [];
    for (let p of patterns) {
      // Use accuracy hits on last 100 as primary metric
      const accObj = calculateAccuracy2D(numbers, p);
      // parse hits & misses from summary
      const m = accObj.summary.match(/Hit (\d+), Miss (\d+), Akurasi ([\d.]+)%/);
      let hits = 0;
      let misses = 0;
      if (m) { hits = parseInt(m[1],10); misses = parseInt(m[2],10); }
      // compute longest miss streak for tie-breaker (derive from table)
      let longestMiss = 0, cur = 0;
      // quick parse accObj.tableHtml for Miss label occurrences sequence (simple approach)
      const rows = accObj.tableHtml.split('<tr>').slice(1).map(r => r);
      for (let r of rows) {
        if (r.includes('Miss')) { cur++; if (cur > longestMiss) longestMiss = cur; }
        else cur = 0;
      }
      results.push({pola:p, hits, misses, acc: hits + misses > 0 ? (hits / (hits + misses) * 100) : 0, longestMiss});
    }
    results.sort((a,b) => {
      if (b.acc !== a.acc) return b.acc - a.acc;
      if (b.longestMiss !== a.longestMiss) return b.longestMiss - a.longestMiss;
      return a.pola.localeCompare(b.pola);
    });
    return results;
  }

  // main predict function triggered by each pola button
  function predict(pola) {
    const raw = document.getElementById('historyBox').value.trim();
    if (!raw) return alert('Masukkan histori terlebih dahulu.');
    const numbers = cleanInput(raw);
    if (!numbers.length) return alert('Tidak ada histori 4-digit valid.');
    const preds = generatePredictions2D(numbers, pola);
    document.getElementById('resultGlobal').textContent = preds.join('*');
    document.getElementById('globalMeta').textContent = `Jumlah kandidat: ${preds.length} (pola ${pola})`;

    // accuracy & table
    const acc = calculateAccuracy2D(numbers, pola);
    document.getElementById('accuracyBox').textContent = acc.summary;
    document.getElementById('testTableBox').innerHTML = acc.tableHtml;
    // clear combo display
    document.getElementById('comboBox').textContent = '';
  }

  // combination: pick top2 patterns and combine their 10-results -> up to 20 unique
  function showCombo() {
    const raw = document.getElementById('historyBox').value.trim();
    if (!raw) return alert('Masukkan histori terlebih dahulu.');
    const numbers = cleanInput(raw);
    if (numbers.length < 2) return alert('Histori minimal 2 baris untuk evaluasi.');
    const ranked = evaluatePatterns(numbers);
    const top2 = ranked.slice(0,2);
    if (top2.length < 2) return alert('Tidak cukup pola untuk kombinasi.');
    const p1 = top2[0].pola, p2 = top2[1].pola;
    const preds1 = generatePredictions2D(numbers, p1);
    const preds2 = generatePredictions2D(numbers, p2);
    const combined = [...new Set([...preds1, ...preds2])]; // preserve order: preds1 then preds2 (Set from array literal preserves first occurrences)
    const info = `Pola: ${p1} + ${p2} (Skor ${top2[0].hits} / ${top2[1].hits})\nTotal angka: ${combined.length}\n${combined.join('*')}`;
    document.getElementById('comboBox').textContent = info;
  }

  function copyResult(id) {
    const el = document.getElementById(id);
    if (!el.textContent || el.textContent.trim() === '') return alert('Tidak ada yang disalin.');
    navigator.clipboard.writeText(el.textContent).then(()=>{ alert('Hasil disalin ke clipboard.'); }).catch(e=>{ alert('Gagal menyalin: '+e); });
  }
</script>
</body>
</html>
