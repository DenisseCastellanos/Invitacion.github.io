<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Invitación | Denisse & Jorge</title>

  <!-- Tipografías elegantes -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">

  <style>
    :root {
      --blanco: #ffffff;
      --hueso: #f5f1ea;
      --cafe: #c8b6a6;
      --negro: #000000;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: 'Montserrat', sans-serif;
      background-color: var(--hueso);
      color: var(--negro);
    }

    /* Contenedor tipo invitación móvil */
    .invitation {
      max-width: 420px;
      margin: 0 auto;
      background: var(--blanco);
      min-height: 100vh;
    }

    header {
      padding: 50px 20px 40px;
      text-align: center;
    }

    header h1 {
      margin: 0;
      font-family: 'Playfair Display', serif;
      font-size: 2.5rem;
      letter-spacing: 2px;
    }

    header p {
      margin: 10px 0;
      font-size: 1rem;
    }

    .divider {
      width: 60px;
      height: 2px;
      background: var(--cafe);
      margin: 25px auto;
    }

    section {
      padding: 40px 25px;
      text-align: center;
    }

    h2 {
      font-family: 'Playfair Display', serif;
      font-size: 1.8rem;
      margin-bottom: 25px;
    }

    /* Countdown vertical */
    #countdown {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 15px;
    }

    .time-box {
      border: 1px solid var(--cafe);
      padding: 15px 10px;
    }

    .time-box span {
      display: block;
      font-size: 1.6rem;
      font-weight: 600;
    }

    /* Galería */
    .gallery {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .gallery div {
      height: 160px;
      background: var(--hueso);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      color: #777;
    }

    /* Eventos */
    .event {
      border: 1px solid var(--cafe);
      padding: 20px;
      margin-bottom: 20px;
      text-align: center;
    }

    .event h3 {
      margin-top: 0;
      font-family: 'Playfair Display', serif;
    }

    /* RSVP */
    form {
      text-align: left;
    }

    label {
      font-size: 0.85rem;
      font-weight: 500;
    }

    input, select, textarea, button {
      width: 100%;
      padding: 10px;
      margin: 8px 0 15px;
      font-family: 'Montserrat', sans-serif;
    }

    button {
      background: var(--negro);
      color: var(--blanco);
      border: none;
      padding: 12px;
      font-size: 1rem;
    }

    footer {
      text-align: center;
      padding: 30px 20px 40px;
      font-size: 0.9rem;
    }

    audio {
      width: 100%;
      margin-top: 20px;
    }
  </style>
</head>
<body>

<div class="invitation">

  <header>
    <h1>Denisse & Jorge</h1>
    <div class="divider"></div>
    <p>Tenemos el honor de invitarte a nuestra boda</p>
    <p><strong>01 · Agosto · 2026</strong></p>

    <audio autoplay loop controls>
      <source src="me-haces-feliz.mp3" type="audio/mpeg">
    </audio>
  </header>

  <section>
    <h2>Cuenta Regresiva</h2>
    <div id="countdown">
      <div class="time-box"><span id="days">0</span>Días</div>
      <div class="time-box"><span id="hours">0</span>Horas</div>
      <div class="time-box"><span id="minutes">0</span>Minutos</div>
      <div class="time-box"><span id="seconds">0</span>Segundos</div>
    </div>
  </section>

  <section>
    <h2>Nuestra Historia</h2>
    <div class="gallery">
      <div>Foto</div>
      <div>Foto</div>
      <div>Foto</div>
      <div>Foto</div>
    </div>
  </section>

  <section>
    <h2>El Gran Día</h2>

    <div class="event">
      <h3>Ceremonia Religiosa</h3>
      <p>4:30 PM</p>
      <p>Iglesia Nuestra Señora de Guadalupe<br>Salud de los Enfermos</p>
    </div>

    <div class="event">
      <h3>Recepción</h3>
      <p>8:30 PM</p>
      <p>Jardín Terracota</p>
    </div>
  </section>

  <section>
    <h2>Confirma tu Asistencia</h2>

    <form onsubmit="sendWhatsApp(event)">
      <label>Nombre completo</label>
      <input type="text" id="name" required>

      <label>¿Asistirás?</label>
      <select id="attendance" required>
        <option value="Sí asistiré">Sí, con gusto</option>
        <option value="No asistiré">No podré asistir</option>
      </select>

      <label>Mensaje</label>
      <textarea id="message" rows="3"></textarea>

      <button type="submit">Confirmar por WhatsApp</button>
    </form>
  </section>

  <footer>
    <p>Con amor,<br>Denisse & Jorge 🤍</p>
  </footer>

</div>

<script>
  const weddingDate = new Date('August 01, 2026 00:00:00').getTime();

  setInterval(() => {
    const now = new Date().getTime();
    const d = weddingDate - now;

    document.getElementById('days').textContent = Math.floor(d / (1000*60*60*24));
    document.getElementById('hours').textContent = Math.floor((d / (1000*60*60)) % 24);
    document.getElementById('minutes').textContent = Math.floor((d / (1000*60)) % 60);
    document.getElementById('seconds').textContent = Math.floor((d / 1000) % 60);
  }, 1000);

  function sendWhatsApp(e) {
    e.preventDefault();
    const name = nameEl.value = document.getElementById('name').value;
    const attendance = document.getElementById('attendance').value;
    const message = document.getElementById('message').value;

    const text = `Hola Jorge 😊%0A%0ASoy ${name}.%0AAsistencia: ${attendance}.%0AMensaje: ${message}`;
    window.open(`https://wa.me/5218119159446?text=${text}`, '_blank');
  }
</script>

</body>
</html>
