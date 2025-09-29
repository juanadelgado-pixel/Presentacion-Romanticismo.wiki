Welcome to the Presentacion-Romanticismo wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>El Romanticismo: La Rebelión del YO (4º ESO)</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Configuración para un estilo Dark/Moody (apropiado para el Romanticismo) y tipografía Inter -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0d1219; /* Fondo oscuro casi negro */
        }
        .romantic-card {
            box-shadow: 0 10px 30px rgba(105, 120, 255, 0.15);
        }
        .slide {
            display: none; /* Oculta todas las diapositivas por defecto */
            /* CAMBIO CLAVE: Se elimina min-height/padding-bottom para mejor integración en Google Sites */
            padding-bottom: 2rem; 
        }
        .slide-content {
            background-color: #1a232e;
            border-radius: 1rem;
            padding: 2rem;
        }
        .border-accent {
            border-color: #6d7fcc; /* Azul grisáceo para acentuar el drama */
        }
        .text-accent {
            color: #b8c2ff;
        }
        .nav-button {
            padding: 10px 20px;
            border-radius: 0.5rem;
            font-weight: 600;
            transition: background-color 0.3s;
        }
        .nav-button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-4xl mx-auto">
        
        <!-- ============================================== -->
        <!-- DIAPOSITIVA 1: INTRODUCCIÓN Y BIENVENIDA -->
        <!-- ============================================== -->
        <div id="slide-1" class="slide flex items-center justify-center text-center">
            <div class="slide-content w-full border-t-8 border-red-400">
                <!-- Imagen para el Título -->
                <img src="https://placehold.co/800x300/222222/cccccc?text=El+Héroe+Romántico+(La+Pasión)" alt="Imagen de un héroe romántico" class="w-full h-auto rounded-lg mb-8 shadow-2xl">
                
                <h1 class="text-5xl md:text-7xl font-extrabold text-white tracking-tighter mt-4">
                    EL ROMANTICISMO: 
                </h1>
                <p class="text-3xl md:text-5xl font-extrabold text-accent mb-6">
                    La Rebelión del YO
                </p>
                <div class="inline-block px-4 py-2 bg-red-400/20 rounded-full">
                    <p class="text-lg md:text-xl text-red-300 font-semibold">
                        4º E.S.O. - Lengua y Literatura (Murcia)
                    </p>
                </div>
                <p class="mt-8 text-xl text-gray-400 italic">Unidad para alumnos bilingües y digitales</p>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- DIAPOSITIVA 2: ÍNDICE DE CONTENIDOS (ACTUALIZADO) -->
        <!-- ============================================== -->
        <div id="slide-2" class="slide">
            <div class="slide-content border-t-4 border-accent">
                <h2 class="text-4xl font-bold text-accent mb-8">Índice de la Unidad</h2>
                <ol class="space-y-4 text-xl text-gray-300 list-decimal list-inside ml-4">
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-red-400">Contexto:</span> El caos del siglo XIX y el despertar del YO.
                    </li>
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-accent">Los Pilares:</span> Subjetivismo, Libertad, Evasión y Naturaleza.
                    </li>
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-green-400">Recursos:</span> Documentales y Video-Ensayos recomendados.
                    </li>
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-yellow-400">Poesía:</span> El Corazón Roto de Gustavo Adolfo Bécquer.
                    </li>
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-purple-400">Prosa:</span> Larra, el Crítico y Bloguero Original.
                    </li>
                    <li class="p-2 border-b border-gray-700 hover:text-white transition duration-200">
                        <span class="font-bold text-white">Proyecto Digital:</span> El *Challenge* del Desengaño (Bilingual Activity).
                    </li>
                    <li class="p-2 hover:text-white transition duration-200">
                        <span class="font-bold text-red-400">Cierre:</span> Resumen y Criterios de Evaluación.
                    </li>
                </ol>
            </div>
        </div>


        <!-- ============================================== -->
        <!-- DIAPOSITIVA 3: CONTEXTO (Original Sección 1) -->
        <!-- ============================================== -->
        <div id="slide-3" class="slide">
            <h2 class="text-3xl font-bold text-white mb-6 border-b border-gray-700 pb-2">3. Contexto: ¿Por qué la Rebelión?</h2>
            
            <!-- Imagen de Contexto -->
            <img src="https://placehold.co/800x200/181818/aaaaaa?text=Paisaje+Lúgubre+(Naturaleza+y+Drama)" alt="Paisaje romántico lúgubre" class="w-full h-auto rounded-lg mb-8 shadow-md">
            
            <div class="grid md:grid-cols-2 gap-8">
                
                <!-- TARJETA 1: ¿Qué es el Romanticismo? (Hook) -->
                <div class="romantic-card bg-[#232b38] p-6 rounded-xl border-t-4 border-accent">
                    <h3 class="text-2xl font-bold text-accent mb-3">La Gran Pregunta</h3>
                    <p class="text-gray-300 text-lg leading-relaxed">¿Qué significa ser **"Romántico"**? No solo se trata de flores y amor. Es un movimiento de finales del siglo XVIII y principios del XIX que prioriza los sentimientos, la pasión y la búsqueda de la <span class="font-semibold text-red-400">LIBERTAD</span>.</p>
                    <p class="mt-4 text-gray-400 italic">⭐ Es la ruptura con las normas y la razón del Neoclasicismo. Es el despertar del <span class="font-semibold text-accent">Self</span> (YO).</p>
                </div>

                <!-- TARJETA 2: El Contexto (Chaos) -->
                <div class="romantic-card bg-[#232b38] p-6 rounded-xl border-t-4 border-red-400">
                    <h3 class="text-2xl font-bold text-red-400 mb-3">España en el Siglo XIX: CAOS</h3>
                    <p class="text-gray-300 text-lg leading-relaxed">El Romanticismo coincide con una época de gran inestabilidad en España (guerras, exilios, crisis). Este caos histórico provoca el **desengaño** y lleva al artista a buscar refugio en su mundo interior.</p>
                    <ul class="list-disc list-inside mt-4 text-gray-300">
                        <li>El individuo se convierte en el centro.</li>
                        <li>Todo es <span class="font-semibold italic">DRAMA</span>.</li>
                        <li>Búsqueda de la <span class="font-semibold">IDENTITY</span>.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- DIAPOSITIVA 4: PILARES (Original Sección 2) -->
        <!-- ============================================== -->
        <div id="slide-4" class="slide">
            <h2 class="text-3xl font-bold text-white mb-6 border-b border-gray-700 pb-2">4. Los Cuatro Pilares del Espíritu Romántico</h2>
            
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
                
                <div class="p-4 bg-[#232b38] rounded-lg text-center border-b-4 border-accent/70 romantic-card">
                    <span class="text-4xl text-accent block mb-1">🎭</span>
                    <p class="font-bold text-white">SUBJETIVISMO</p>
                    <p class="text-xs text-gray-400 italic">Prioridad al Sentimiento (FEELING)</p>
                </div>
                
                <div class="p-4 bg-[#232b38] rounded-lg text-center border-b-4 border-red-400/70 romantic-card">
                    <span class="text-4xl text-red-400 block mb-1">🕊️</span>
                    <p class="font-bold text-white">LIBERTAD</p>
                    <p class="text-xs text-gray-400 italic">Rechazo de las Reglas (REBELLION)</p>
                </div>

                <div class="p-4 bg-[#232b38] rounded-lg text-center border-b-4 border-green-400/70 romantic-card">
                    <span class="text-4xl text-green-400 block mb-1">🏰</span>
                    <p class="font-bold text-white">EVASIÓN</p>
                    <p class="text-xs text-gray-400 italic">Huida al Pasado o lo Exótico (ESCAPE)</p>
                </div>

                <div class="p-4 bg-[#232b38] rounded-lg text-center border-b-4 border-yellow-400/70 romantic-card">
                    <span class="text-4xl text-yellow-400 block mb-1">⛈️</span>
                    <p class="font-bold text-white">NATURALEZA</p>
                    <p class="text-xs text-gray-400 italic">Reflejo del Ánimo (MOOD)</p>
                </div>

            </div>
            
            <div class="mt-8 slide-content">
                <h3 class="text-2xl font-bold text-white mb-3">Temas Clave</h3>
                <ul class="list-disc list-inside text-gray-300 ml-4">
                    <li>El Amor Absoluto (Pasión o Muerte)</li>
                    <li>La Muerte como única vía de Escape.</li>
                    <li>Lo Sobrenatural y el Misterio.</li>
                    <li>La Crítica de la Sociedad.</li>
                </ul>
            </div>
        </div>
        
        <!-- ============================================== -->
        <!-- DIAPOSITIVA 5: RECURSOS AUDIOVISUALES (NUEVA) -->
        <!-- ============================================== -->
        <div id="slide-5" class="slide">
            <div class="slide-content border-t-4 border-green-400">
                <h2 class="text-3xl font-bold text-green-400 mb-6 border-b border-gray-700 pb-2">5. Recursos Audiovisuales: El Romanticismo en Pantalla</h2>
                <p class="text-gray-300 text-lg mb-6">Para entender mejor el *drama* y la <span class="text-yellow-400 font-semibold">REBELLION</span>, usaremos vídeos y documentales:</p>

                <div class="space-y-6">
                    <div class="p-4 bg-gray-800/50 rounded-lg border-l-4 border-red-400">
                        <h3 class="font-bold text-xl text-red-300 mb-1">🎭 El Drama y el Caos (Goya)</h3>
                        <p class="text-gray-400">Fragmentos de documentales sobre las **Pinturas Negras de Goya** (Visión del miedo y lo irracional). Clave para entender el contexto.</p>
                    </div>

                    <div class="p-4 bg-gray-800/50 rounded-lg border-l-4 border-accent">
                        <h3 class="font-bold text-xl text-accent mb-1">🕊️ La Intimidad Poética (Bécquer)</h3>
                        <p class="text-gray-400">Documentales sobre la vida de **Gustavo Adolfo Bécquer** o análisis de sus Rimas. Centrado en el Ideal Inalcanzable y la melancolía.</p>
                    </div>

                    <div class="p-4 bg-gray-800/50 rounded-lg border-l-4 border-yellow-400">
                        <h3 class="font-bold text-xl text-yellow-300 mb-1">💻 La Crítica Digital (Larra)</h3>
                        <p class="text-gray-400">Video-ensayos modernos que analizan a Larra como el **primer bloguero** o *hater*. Inspírate para tu proyecto digital.</p>
                    </div>
                </div>

            </div>
        </div>

        <!-- ============================================== -->
        <!-- DIAPOSITIVA 6: POESÍA - GUSTAVO ADOLFO BÉCQUER (RENUMERADA) -->
        <!-- ============================================== -->
        <div id="slide-6" class="slide">
            <div class="romantic-card bg-[#232b38] p-8 rounded-xl border border-accent/30">
                <h2 class="text-3xl font-bold text-accent mb-4">6. La Poesía: Gustavo Adolfo Bécquer</h2>
                
                <!-- Imagen de Bécquer -->
                <img src="https://placehold.co/800x250/181818/aaaaaa?text=El+Ideal+Inalcanzable+(Bécquer)" alt="Imagen que representa el ideal inalcanzable" class="w-full h-auto rounded-lg mb-6 shadow-md">
                
                <p class="text-gray-300 mb-4">Gustavo Adolfo Bécquer es el poeta de la intimidad y del **ideal inalcanzable**. Su poesía es un lamento por lo que no se pudo alcanzar: el amor, la felicidad, el ideal.</p>
                
                <div class="bg-gray-800/50 p-4 rounded-lg border-l-4 border-red-400 mt-6">
                    <h3 class="font-semibold text-xl text-red-400 mb-2">Análisis de la Rima LIII (Extracto)</h3>
                    <blockquote class="text-gray-200 italic border-l-4 border-red-400 pl-4 my-3">
                        <p>"Volverán las oscuras golondrinas / en tu balcón sus nidos a colgar, / y otra vez con el ala a sus cristales / jugando llamarán."</p>
                        <p class="mt-2">...pero aquellas que el vuelo refrenaban / y que mi dicha y mi belleza vieron, / aquellas que aprendieron nuestros nombres... / <span class="font-bold text-red-300">¡esas... no volverán!</span></p>
                    </blockquote>
                    <p class="text-sm text-gray-400 mt-4">El sentimiento: Aunque la vida continúa (las golondrinas vuelven), la intensidad de su amor y pasión es **irrepetible**. Este es el **amor absoluto** romántico.</p>
                </div>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- DIAPOSITIVA 7: PROSA Y PROYECTO DIGITAL (RENUMERADA) -->
        <!-- ============================================== -->
        <div id="slide-7" class="slide">
            <div class="romantic-card bg-[#232b38] p-8 rounded-xl border border-accent/30">
                <h2 class="text-3xl font-bold text-white mb-4">7. Larra: El Crítico y el Bloguero Original</h2>
                
                <!-- Imagen de Larra/Crítica -->
                <img src="https://placehold.co/800x250/181818/aaaaaa?text=El+Ojo+Crítico+(Larra)" alt="Imagen de un escritor de prensa del siglo XIX" class="w-full h-auto rounded-lg mb-6 shadow-md">

                <p class="text-gray-300 mb-4">Mariano José de Larra, con su seudónimo **Fígaro**, fue el gran periodista romántico. No busca el amor, sino denunciar el **DESENGAÑO SOCIAL** y la crítica a las costumbres de la época.</p>
                
                <div class="bg-gray-800/50 p-4 rounded-lg border-l-4 border-yellow-400 mt-6">
                    <h3 class="font-semibold text-xl text-yellow-400 mb-2">¡Tu Challenge Digital! (Project work)</h3>
                    <p class="text-gray-200">En grupos, crearéis un:</p>
                    <ul class="list-disc list-inside mt-3 text-gray-300 ml-4">
                        <li><span class="font-bold text-accent">Vlog / Podcast:</span> O un artículo de opinión moderno (tipo *Post*) usando el espíritu pesimista de Larra.</li>
                        <li><span class="font-bold text-accent">Tema:</span> Una frustración o desengaño social actual (ej. la burocracia, la pereza, la hipocresía en redes).</li>
                        <li><span class="font-bold text-accent">Bilingual Twist:</span> Usar al menos 5 términos de crítica social en inglés (**Disappointment, Frustration, Hypocrisy, Rebellion, Identity**) en el guion o texto.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- DIAPOSITIVA 8: CIERRE Y EVALUACIÓN (RENUMERADA) -->
        <!-- ============================================== -->
        <div id="slide-8" class="slide">
            <div class="slide-content border-t-4 border-purple-400">
                <h2 class="text-4xl font-bold text-purple-400 mb-8">8. Cierre: Criterios de Evaluación</h2>
                <p class="text-xl text-gray-300 mb-6">Para esta unidad, no solo evaluaremos lo que sabes, sino cómo aplicas ese conocimiento de forma crítica y digital.</p>
                
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="p-4 bg-[#232b38] rounded-lg">
                        <h3 class="font-bold text-white mb-2">Conocimiento Literario (30%)</h3>
                        <p class="text-sm text-gray-400">Identificación de autores, características (Subjetivismo, Evasión) y temas del Romanticismo.</p>
                    </div>
                    <div class="p-4 bg-[#232b38] rounded-lg">
                        <h3 class="font-bold text-white mb-2">Proyecto Digital (40%)</h3>
                        <p class="text-sm text-gray-400">Calidad, coherencia y creatividad de vuestro *Vlog* o Artículo de Crítica Social (estilo Larra).</p>
                    </div>
                    <div class="p-4 bg-[#232b38] rounded-lg">
                        <h3 class="font-bold text-white mb-2">Competencia Bilingüe (20%)</h3>
                        <p class="text-sm text-gray-400">Capacidad de adaptar o traducir el mensaje romántico y usar vocabulario específico en inglés.</p>
                    </div>
                    <div class="p-4 bg-[#232b38] rounded-lg">
                        <h3 class="font-bold text-white mb-2">Participación y Reflexión (10%)</h3>
                        <p class="text-sm text-gray-400">Contribución en debates y tareas de clase (ej. *Moodboard*).</p>
                    </div>
                </div>
                
                <p class="mt-8 text-center text-gray-400">¡Que empiece la rebelión! (Let the Rebellion begin!)</p>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- CONTROLES DE NAVEGACIÓN (CAMBIO CLAVE: Ya no es fijo) -->
        <!-- ============================================== -->
        <div class="p-4 bg-[#1a232e] border-t border-gray-700 shadow-xl mt-8 rounded-lg">
            <div class="flex justify-between items-center">
                <button id="prevBtn" class="nav-button bg-accent text-gray-900 hover:bg-accent/80" onclick="changeSlide(-1)" disabled>
                    < Anterior
                </button>
                <span id="slideCounter" class="text-white font-semibold text-lg">1 de 8</span>
                <button id="nextBtn" class="nav-button bg-red-400 text-gray-900 hover:bg-red-400/80" onclick="changeSlide(1)">
                    Siguiente >
                </button>
            </div>
        </div>

    </div>

    <!-- SCRIPT PARA CONTROLAR LAS DIAPOSITIVAS -->
    <script>
        // Variables de estado
        let currentSlide = 1;
        const totalSlides = 8; // Actualizado a 8

        // Elementos de la UI
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');
        const slideCounter = document.getElementById('slideCounter');

        // Función para mostrar la diapositiva actual
        function showSlide(n) {
            const slides = document.getElementsByClassName("slide");
            
            // Oculta todas las diapositivas
            for (let i = 0; i < slides.length; i++) {
                slides[i].style.display = "none";
            }
            
            // Asegura que n esté dentro de los límites
            if (n > totalSlides) { currentSlide = totalSlides; }
            if (n < 1) { currentSlide = 1; }

            // Muestra la diapositiva actual
            document.getElementById(`slide-${currentSlide}`).style.display = "block";

            // Actualiza el contador
            slideCounter.textContent = `${currentSlide} de ${totalSlides}`;

            // Controla los botones de navegación
            prevBtn.disabled = currentSlide === 1;
            nextBtn.disabled = currentSlide === totalSlides;
        }

        // Función para cambiar de diapositiva (adelante/atrás)
        function changeSlide(n) {
            currentSlide += n;
            showSlide(currentSlide);
        }

        // Inicializa la presentación al cargar
        window.onload = function() {
            showSlide(currentSlide);
        };
    </script>
</body>
</html>
