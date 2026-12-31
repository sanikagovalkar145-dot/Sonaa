# Sonaa
A little New Year surprise for Sonaaa ❤️
index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Sonaaa ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Georgia, serif;
  color: #70233f;
  text-align: center;
  background: linear-gradient(135deg, #ffe0eb, #fff5f7, #ffd6e4);
}

main {
  max-width: 750px;
  margin: auto;
  padding: 25px 15px 110px;
}

section {
  background: rgba(255,255,255,.85);
  padding: 30px 22px;
  margin: 22px 0;
  border-radius: 25px;
  box-shadow: 0 8px 25px #a52a4b15;
}

h1 {
  color: #d6336c;
  font-size: 55px;
}

h2 {
  color: #c52c5c;
}

p {
  font-size: 18px;
  line-height: 1.8;
}

.heart {
  color: #e63970;
  font-size: 30px;
}

.promise {
  background: #fff0f5;
  padding: 15px;
  border-radius: 15px;
  margin: 12px 0;
}

button {
  background: #d6336c;
  color: white;
  border: none;
  padding: 14px 23px;
  border-radius: 30px;
  font-size: 16px;
  cursor: pointer;
}

.player {
  position: fixed;
  bottom: 15px;
  right: 12px;
  background: white;
  padding: 12px;
  border-radius: 18px;
  box-shadow: 0 5px 20px #0002;
  z-index: 10;
}

.player audio {
  width: 210px;
  max-width: 55vw;
}

.hidden {
  display: none;
}
</style>
</head>

<body>

<main>

<section>
  <div class="heart">♡ ✨ ♡</div>
  <h1>Happy New Year<br>Sonaaa ❤️</h1>
  <p>
    A new year, new memories,
    and another beautiful chapter.
  </p>
  <p>I've made something special for you. 💗</p>
</section>

<section>
  <h2>Dear Sonaaa 💌</h2>
  <p>
    As this new year begins, I just want
    you to know how special you are to me.

    Thank you for being part of my days,
    for all the little moments, smiles,
    and beautiful memories.

    I hope this year brings you happiness,
    success, peace and everything your
    heart wishes for.

    Whatever this year brings, I hope
    we keep supporting each other,
    laughing together and making
    unforgettable memories.

    Happy New Year, my favourite person.

    Always cheering for you. ❤️
  </p>
  <div class="heart">♥</div>
</section>

<section>
  <h2>Just a few reminders 🥹</h2>

  <div class="promise">
    You deserve all the happiness in the world.
  </div>

  <div class="promise">
    Never stop believing in yourself.
  </div>

  <div class="promise">
    I'm always proud of you.
  </div>

  <div class="promise">
    May all your dreams come true.
  </div>
</section>

<section>
  <h2>Our New Year Promises ✨</h2>

  <div class="promise">
    More laughter and silly conversations.
  </div>

  <div class="promise">
    More beautiful memories together.
  </div>

  <div class="promise">
    Always supporting each other's dreams.
  </div>

  <div class="promise">
    Making this year unforgettable.
  </div>
</section>

<section>
  <h2>One Last Surprise 🎁</h2>

  <p>
    My biggest wish is to see you happy,
    successful and smiling throughout
    this beautiful year.
  </p>

  <button onclick="document.getElementById('surprise').classList.toggle('hidden')">
    Tap Here ❤️
  </button>

  <p id="surprise" class="hidden">
    Surpriseee Sonaaa!! 🥹❤️

    You are one of my favourite parts
    of this story.

    Here's to another year of beautiful
    memories, happiness and togetherness.

    HAPPY NEW YEAR 2027! 💗
  </p>
</section>

</main>

<div class="player">
  🎶 Our little soundtrack
  <audio controls>
    <source src="song.mp3" type="audio/mpeg">
  </audio>
</div>

</body>
</html>
