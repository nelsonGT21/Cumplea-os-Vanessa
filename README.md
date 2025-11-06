<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mensaje de Cumpleaños Animado</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #purple; /* Fondo morado para coincidir con la imagen */
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            flex-direction: column;
            text-align: center;
            color: white;
        }
        #character {
            width: 100%;
            max-width: 300px;
            height: auto;
        }
        #mouth {
            transition: transform 0.2s;
        }
        .speaking #mouth {
            transform: scaleY(1.5); /* Animación simple de boca abriéndose */
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
        }
        @media (max-width: 600px) {
            #character {
                max-width: 80%;
            }
        }
    </style>
</head>
<body>
    <h1>Mensaje de Cumpleaños de las Guerreras Kpop</h1>
    <svg id="character" viewBox="0 0 200 300" xmlns="http://www.w3.org/2000/svg">
        <!-- Representación simple y programática del personaje: cabeza, cabello morado en trenza, chaqueta amarilla -->
        <!-- Cabeza -->
        <circle cx="100" cy="100" r="50" fill="#ffdab9" /> <!-- Piel clara -->
        <!-- Ojos -->
        <ellipse cx="80" cy="90" rx="5" ry="8" fill="black" />
        <ellipse cx="120" cy="90" rx="5" ry="8" fill="black" />
        <!-- Cabello morado en moño y trenza -->
        <path d="M100 50 Q120 30 140 50 Q160 70 140 90 Q120 110 100 90 Q80 110 60 90 Q40 70 60 50 Q80 30 100 50" fill="#9370db" /> <!-- Moño superior -->
        <rect x="90" y="100" width="20" height="100" fill="#9370db" transform="rotate(-10 100 150)" /> <!-- Trenza simplificada -->
        <!-- Chaqueta amarilla con detalles -->
        <rect x="50" y="140" width="100" height="100" fill="#ffd700" /> <!-- Chaqueta amarilla -->
        <path d="M50 140 L50 240 L100 200 L150 240 L150 140 Z" fill="#ffd700" /> <!-- Forma de chaqueta -->
        <circle cx="100" cy="160" r="10" fill="silver" /> <!-- Collar -->
        <!-- Boca (animable) -->
        <ellipse id="mouth" cx="100" cy="120" rx="20" ry="5" fill="red" />
    </svg>
    <button onclick="playMessage()">Reproducir Mensaje</button>

    <script>
        function playMessage() {
            const message = "Hola Vanessa tu mama me conto que hoy es tu cumpleaños y me alegro muchisimo saber que eres admiradora de mi musica y de nosotras ya cumples 7 añitos y que emocion verte crecer te he visto cantar y bailar nuestras canciones y lo haces muy bien quiero desearte un cumpleaños maravillloso de parte de las Guerreras Kpop y de tu mama.";
            const utterance = new SpeechSynthesisUtterance(message);
            utterance.lang = 'es-ES'; // Idioma español

            // Animar la boca mientras habla
            const character = document.getElementById('character');
            utterance.onstart = () => {
                character.classList.add('speaking');
                // Animación simple de boca abriéndose y cerrándose
                const interval = setInterval(() => {
                    const mouth = document.getElementById('mouth');
                    mouth.setAttribute('ry', Math.random() * 10 + 5);
                }, 200);
                utterance.onend = () => {
                    clearInterval(interval);
                    character.classList.remove('speaking');
                    mouth.setAttribute('ry', 5); // Resetear boca
                };
            };

            // Seleccionar una voz en español si está disponible
            speechSynthesis.onvoiceschanged = () => {
                const voices = speechSynthesis.getVoices();
                const spanishVoice = voices.find(voice => voice.lang === 'es-ES');
                if (spanishVoice) utterance.voice = spanishVoice;
            };

            speechSynthesis.speak(utterance);
        }
    </script>
</body>
</html>
