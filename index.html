# guitara.py
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aprenda Guitarra - Acordes Básicos</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #1a1a1a;
      color: #ffffff;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px;
      margin: 0;
    }

    h1 {
      color: #ff9800;
      margin-bottom: 10px;
    }

    p {
      color: #ccc;
      margin-bottom: 20px;
    }

    .container {
      background-color: #2a2a2a;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.5);
      max-width: 500px;
      width: 100%;
      text-align: center;
    }

    .btn-group {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 25px;
      flex-wrap: wrap;
    }

    button {
      background-color: #333;
      color: #fff;
      border: 2px solid #e019ff;
      padding: 10px 18px;
      border-radius: 6px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
      transition: 0.2s;
    }

    button:hover, button.active {
      background-color: #9211e3;
      color: #1a1a1a;
    }

    /* Desenho da Escala do Violão/Guitarra */
    .fretboard {
      display: grid;
      grid-template-rows: repeat(6, 30px);
      background-color: #5c3a21;
      border-left: 8px solid #d4af37; /* Pestana */
      border-right: 2px solid #666;
      border-radius: 4px;
      position: relative;
      margin: 20px 0;
      padding: 5px 0;
    }

    .string {
      border-bottom: 2px solid #aaa;
      position: relative;
      display: flex;
      justify-content: space-around;
      align-items: center;
    }

    .string:last-child {
      border-bottom: none;
    }

    .fret {
      width: 25%;
      height: 100%;
      border-right: 3px solid #888; /* Trastes */
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .note {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background-color: #e91e63;
      color: white;
      font-size: 12px;
      font-weight: bold;
      display: flex;
      justify-content: center;
      align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.4);
    }

    .chord-info {
      background-color: #1a1a1a;
      padding: 15px;
      border-radius: 8px;
      text-align: left;
    }

    .chord-info h3 {
      margin-top: 0;
      color: #ff9800;
    }

    .chord-info ul {
      margin: 0;
      padding-left: 20px;
      color: #ddd;
    }
  </style>
</head>
<body>

  <h1>🎸 Aprenda Acordes de Guitarra</h1>
  <p>Selecione um acorde abaixo para ver a posição dos dedos no braço do instrumento:</p>

  <div class="container">
    <div class="btn-group">
      <button onclick="showChord('C')" class="active">Dó (C)</button>
      <button onclick="showChord('G')">Sol (G)</button>
      <button onclick="showChord('Am')">Lá Menor (Am)</button>
      <button onclick="showChord('E')">Mi (E)</button>
    </div>

    <h2 id="chord-name">Dó Maior (C)</h2>

    <div class="fretboard" id="fretboard">
      </div>

    <div class="chord-info">
      <h3>Como tocar:</h3>
      <ul id="instructions">
        </ul>
    </div>
  </div>

  <script>
    // Dados dos acordes: [corda (1-6, onde 1 é a mais fina), casa (1-4), número do dedo]
    const chords = {
      'C': {
        name: 'Dó Maior (C)',
        notes: [
          { string: 2, fret: 1, finger: 1 },
          { string: 4, fret: 2, finger: 2 },
          { string: 5, fret: 3, finger: 3 }
        ],
        instructions: [
          'Dedo 1 na Casa 1 da 2ª corda (Si)',
          'Dedo 2 na Casa 2 da 4ª corda (Réis)',
          'Dedo 3 na Casa 3 da 5ª corda (Lá)',
          'Toque da 5ª corda para baixo.'
        ]
      },
      'G': {
        name: 'Sol Maior (G)',
        notes: [
          { string: 1, fret: 3, finger: 3 },
          { string: 5, fret: 2, finger: 1 },
          { string: 6, fret: 3, finger: 2 }
        ],
        instructions: [
          'Dedo 1 na Casa 2 da 5ª corda (Lá)',
          'Dedo 2 na Casa 3 da 6ª corda (Lá grave)',
          'Dedo 3 na Casa 3 da 1ª corda (Lá fina)',
          'Toque todas as 6 cordas.'
        ]
      },
      'Am': {
        name: 'Lá Menor (Am)',
        notes: [
          { string: 2, fret: 1, finger: 1 },
          { string: 3, fret: 2, finger: 3 },
          { string: 4, fret: 2, finger: 2 }
        ],
        instructions: [
          'Dedo 1 na Casa 1 da 2ª corda (Si)',
          'Dedo 2 na Casa 2 da 4ª corda (Lá)',
          'Dedo 3 na Casa 2 da 3ª corda (Sol)',
          'Toque da 5ª corda para baixo.'
        ]
      },
      'E': {
        name: 'Mi Maior (E)',
        notes: [
          { string: 3, fret: 1, finger: 1 },
          { string: 4, fret: 2, finger: 3 },
          { string: 5, fret: 2, finger: 2 }
        ],
        instructions: [
          'Dedo 1 na Casa 1 da 3ª corda (Sol)',
          'Dedo 2 na Casa 2 da 5ª corda (Lá)',
          'Dedo 3 na Casa 2 da 4ª corda (Lá)',
          'Toque todas as 6 cordas.'
        ]
      }
    };

    function renderFretboard(chordKey) {
      const fretboard = document.getElementById('fretboard');
      fretboard.innerHTML = '';
      const chord = chords[chordKey];

      // Desenhar as 6 cordas (6 = Mi grave no topo, 1 = Mi fina embaixo)
      for (let stringNum = 6; stringNum >= 1; stringNum--) {
        const stringDiv = document.createElement('div');
        stringDiv.className = 'string';

        // Desenhar 4 casas por corda
        for (let fretNum = 1; fretNum <= 4; fretNum++) {
          const fretDiv = document.createElement('div');
          fretDiv.className = 'fret';

          // Verificar se há uma nota nesta posição
          const note = chord.notes.find(n => n.string === stringNum && n.fret === fretNum);
          if (note) {
            const noteEl = document.createElement('div');
            noteEl.className = 'note';
            noteEl.innerText = note.finger; // Exibe o número do dedo
            fretDiv.appendChild(noteEl);
          }

          stringDiv.appendChild(fretDiv);
        }

        fretboard.appendChild(stringDiv);
      }
    }

    function showChord(chordKey) {
      // Atualizar título e lista
      const chord = chords[chordKey];
      document.getElementById('chord-name').innerText = chord.name;
      
      const instructionsEl = document.getElementById('instructions');
      instructionsEl.innerHTML = chord.instructions.map(inst => `<li>${inst}</li>`).join('');

      // Renderizar o braço da guitarra
      renderFretboard(chordKey);

      // Atualizar classe dos botões
      document.querySelectorAll('.btn-group button').forEach(btn => {
        btn.classList.remove('active');
        if (btn.getAttribute('onclick').includes(`'${chordKey}'`)) {
          btn.classList.add('active');
        }
      });
    }

    // Inicializar com o acorde de C (Dó)
    showChord('C');
  </script>
</body>
</html>