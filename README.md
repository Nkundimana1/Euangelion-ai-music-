

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>EUANGELION AI MUSIC</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #0b1020;
      color: white;
    }

    header {
      text-align: center;
      padding: 35px 15px;
      background: linear-gradient(135deg, #172554, #713f12);
    }

    header h1 {
      color: #facc15;
      font-size: 27px;
    }

    header p {
      color: #e5e7eb;
    }

    main {
      max-width: 650px;
      margin: 25px auto;
      padding: 15px;
    }

    .card {
      background: #172033;
      padding: 22px;
      border-radius: 15px;
      border: 1px solid #334155;
    }

    h2 {
      color: #facc15;
      text-align: center;
    }

    label {
      display: block;
      margin-top: 18px;
      margin-bottom: 8px;
      font-weight: bold;
      color: #facc15;
    }

    input, select, textarea {
      width: 100%;
      padding: 13px;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #0b1020;
      color: white;
      font-size: 16px;
    }

    textarea {
      min-height: 130px;
      resize: vertical;
    }

    button {
      width: 100%;
      padding: 15px;
      margin-top: 20px;
      background: #eab308;
      color: #111827;
      border: none;
      border-radius: 9px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: #facc15;
    }

    #result {
      display: none;
      margin-top: 20px;
      padding: 15px;
      background: #0b1020;
      border-radius: 10px;
      overflow-wrap: anywhere;
    }

    footer {
      text-align: center;
      padding: 25px;
      color: #94a3b8;
    }
  </style>
</head>

<body>

  <header>
    <h1>🎵 EUANGELION AI MUSIC</h1>
    <p>Create Gospel Music with Artificial Intelligence</p>
    <p>Faith • Worship • Inspiration</p>
  </header>

  <main>
    <div class="card">

      <h2>🎶 Create Your Gospel Song</h2>

      <label>Song Title</label>
      <input
        type="text"
        id="title"
        placeholder="Enter song title"
      >

      <label>Choose Language</label>
      <select id="language">
        <option>English</option>
        <option>French</option>
        <option>Kinyarwanda</option>
        <option>Kiswahili</option>
        <option>Lingala</option>
        <option>Spanish</option>
      </select>

      <label>Music Style</label>
      <select id="style">
        <option>Contemporary Gospel</option>
        <option>Afro Gospel</option>
        <option>Worship</option>
        <option>Traditional Gospel</option>
        <option>Choir Gospel</option>
        <option>Cinematic Gospel</option>
        <option>Gospel Jazz</option>
        <option>Acoustic Gospel</option>
      </select>

      <label>Choose Voice</label>
      <select id="voice">
        <option>Male Voice</option>
        <option>Female Voice</option>
        <option>Choir</option>
        <option>Duet</option>
      </select>

      <label>Song Lyrics or Description</label>
      <textarea
        id="lyrics"
        placeholder="Write your lyrics or describe your song..."
      ></textarea>

      <button onclick="generateSong()">
        ✨ GENERATE SONG PROMPT
      </button>

      <div id="result">
        <h3>🎼 Your Music Prompt</h3>
        <p id="output"></p>

        <button onclick="copyPrompt()">
          COPY MUSIC PROMPT
        </button>
      </div>

    </div>
  </main>

  <footer>
    <p>© 2026 EUANGELION AI MUSIC</p>
    <p>Created by Pastor NKUNDIMANA Barnabe</p>
    <p>Faith • Music • Technology</p>
  </footer>

  <script>
    function generateSong() {

      const title = document.getElementById("title").value;
      const language = document.getElementById("language").value;
      const style = document.getElementById("style").value;
      const voice = document.getElementById("voice").value;
      const lyrics = document.getElementById("lyrics").value;

      if (!title.trim() || !lyrics.trim()) {
        alert("Please enter the song title and lyrics.");
        return;
      }

      const prompt =
        "Create an original Gospel song titled: " + title +
        ". Language: " + language +
        ". Music style: " + style +
        ". Voice: " + voice +
        ". Lyrics: " + lyrics +
        ". Create inspiring, high-quality Christian Gospel music.";

      document.getElementById("output").textContent = prompt;

      document.getElementById("result").style.display = "block";
    }

    function copyPrompt() {

      const prompt = document.getElementById("output").textContent;

      navigator.clipboard.writeText(prompt)
        .then(function() {
          alert("Music prompt copied successfully!");
        })
        .catch(function() {
          alert("Please select and copy the music prompt.");
        });

    }
  </script>

</body>
</html>
