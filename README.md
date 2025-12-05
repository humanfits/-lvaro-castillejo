<!DOCTYPE html>

<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Álvaro Castillejo | Programa Recuperación | Parte 1/2</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600;700&family=Roboto+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Military Spanish Colors */
            --military-dark: #1a1f16;
            --military-olive: #3d4a2c;
            --military-green: #4a5d3a;
            --military-earth: #5c4f3c;
            --military-gold: #d4af37;
            --military-gold-dark: #b8911f;
            --spanish-red: #c60b1e;
            --text-primary: #e8e6e1;
            --text-secondary: #a8a598;
            --text-muted: #6b6b5a;
            --border-color: #4a5d3a;
            --shadow-color: rgba(0, 0, 0, 0.6);
        }

```
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: 'Roboto Mono', monospace;
        background: linear-gradient(135deg, var(--military-dark) 0%, #0f1410 50%, var(--military-dark) 100%);
        color: var(--text-primary);
        line-height: 1.6;
        min-height: 100vh;
        overflow-x: hidden;
        position: relative;
    }

    /* Subtle military pattern overlay */
    body::before {
        content: '';
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-image: 
            repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(77, 93, 58, 0.03) 10px, rgba(77, 93, 58, 0.03) 20px),
            repeating-linear-gradient(-45deg, transparent, transparent 10px, rgba(77, 93, 58, 0.03) 10px, rgba(77, 93, 58, 0.03) 20px);
        pointer-events: none;
        z-index: 0;
    }

    .container {
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
        position: relative;
        z-index: 1;
    }

    /* Header Section */
    .header {
        background: linear-gradient(135deg, var(--military-olive), var(--military-green));
        border: 2px solid var(--military-gold);
        border-radius: 0;
        padding: 30px;
        margin-bottom: 30px;
        box-shadow: 
            0 8px 16px var(--shadow-color),
            inset 0 1px 0 rgba(255, 255, 255, 0.1);
        position: relative;
        overflow: hidden;
        animation: slideDown 0.8s ease-out;
    }

    .header::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 200%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.1), transparent);
        animation: shine 3s infinite;
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @keyframes shine {
        0%, 100% { transform: translateX(-100%); }
        50% { transform: translateX(100%); }
    }

    .athlete-name {
        font-family: 'Oswald', sans-serif;
        font-size: 2.8rem;
        font-weight: 700;
        color: var(--military-gold);
        text-transform: uppercase;
        letter-spacing: 3px;
        margin-bottom: 10px;
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
    }

    .program-title {
        font-family: 'Oswald', sans-serif;
        font-size: 1.2rem;
        color: var(--text-secondary);
        text-transform: uppercase;
        letter-spacing: 2px;
        margin-bottom: 20px;
    }

    .medical-note {
        background: rgba(198, 11, 30, 0.15);
        border-left: 4px solid var(--spanish-red);
        padding: 15px;
        border-radius: 4px;
        font-size: 0.9rem;
        color: var(--text-primary);
        margin-bottom: 15px;
    }

    .medical-note strong {
        color: var(--spanish-red);
        font-weight: 700;
    }

    .progress-bar-container {
        background: rgba(0, 0, 0, 0.3);
        border-radius: 20px;
        height: 30px;
        overflow: hidden;
        position: relative;
        margin-top: 20px;
    }

    .progress-bar {
        background: linear-gradient(90deg, var(--military-gold-dark), var(--military-gold));
        height: 100%;
        width: 41.67%; /* 5 out of 12 days */
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: 700;
        font-size: 0.85rem;
        color: var(--military-dark);
        position: relative;
        animation: progressLoad 1.5s ease-out;
    }

    @keyframes progressLoad {
        from { width: 0; }
        to { width: 41.67%; }
    }

    .progress-text {
        position: absolute;
        right: 15px;
        top: 50%;
        transform: translateY(-50%);
        font-size: 0.8rem;
        color: var(--text-muted);
        font-weight: 700;
    }

    /* Day Cards */
    .day-card {
        background: linear-gradient(135deg, rgba(61, 74, 44, 0.4), rgba(47, 59, 28, 0.4));
        border: 1px solid var(--border-color);
        border-left: 4px solid var(--military-gold);
        padding: 25px;
        margin-bottom: 25px;
        border-radius: 8px;
        box-shadow: 0 6px 12px var(--shadow-color);
        backdrop-filter: blur(10px);
        animation: fadeInUp 0.6s ease-out backwards;
        position: relative;
        overflow: hidden;
    }

    .day-card:nth-child(1) { animation-delay: 0.1s; }
    .day-card:nth-child(2) { animation-delay: 0.2s; }
    .day-card:nth-child(3) { animation-delay: 0.3s; }
    .day-card:nth-child(4) { animation-delay: 0.4s; }
    .day-card:nth-child(5) { animation-delay: 0.5s; }

    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .day-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20px;
        padding-bottom: 15px;
        border-bottom: 2px solid var(--border-color);
    }

    .day-number {
        font-family: 'Oswald', sans-serif;
        font-size: 2.5rem;
        font-weight: 700;
        color: var(--military-gold);
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
    }

    .day-focus {
        font-family: 'Oswald', sans-serif;
        font-size: 1.1rem;
        color: var(--text-secondary);
        text-transform: uppercase;
        text-align: right;
        letter-spacing: 1px;
    }

    .section {
        margin-bottom: 20px;
    }

    .section-title {
        font-family: 'Oswald', sans-serif;
        font-size: 1.3rem;
        color: var(--military-gold);
        text-transform: uppercase;
        margin-bottom: 12px;
        letter-spacing: 1px;
        display: inline-block;
        position: relative;
        padding-left: 15px;
    }

    .section-title::before {
        content: '▸';
        position: absolute;
        left: 0;
        color: var(--spanish-red);
    }

    .exercise-block {
        background: rgba(0, 0, 0, 0.25);
        padding: 15px;
        margin-bottom: 12px;
        border-radius: 4px;
        border-left: 3px solid var(--military-earth);
    }

    .exercise-header {
        font-weight: 700;
        color: var(--text-primary);
        margin-bottom: 8px;
        font-size: 1rem;
    }

    .exercise-list {
        list-style: none;
        padding-left: 0;
    }

    .exercise-list li {
        padding: 6px 0;
        padding-left: 20px;
        position: relative;
        color: var(--text-secondary);
        font-size: 0.95rem;
    }

    .exercise-list li::before {
        content: '•';
        position: absolute;
        left: 5px;
        color: var(--military-gold);
        font-weight: bold;
    }

    .superset {
        background: rgba(212, 175, 55, 0.1);
        border-left-color: var(--military-gold);
    }

    .rehab {
        background: rgba(198, 11, 30, 0.1);
        border-left-color: var(--spanish-red);
    }

    .core-work {
        background: rgba(74, 93, 58, 0.15);
        border-left-color: var(--military-green);
    }

    /* Footer */
    .footer {
        text-align: center;
        padding: 30px;
        margin-top: 40px;
        border-top: 1px solid var(--border-color);
        color: var(--text-muted);
        font-size: 0.85rem;
    }

    .footer-badge {
        display: inline-block;
        padding: 10px 20px;
        background: linear-gradient(135deg, var(--military-olive), var(--military-green));
        border: 1px solid var(--military-gold);
        border-radius: 4px;
        color: var(--military-gold);
        font-weight: 700;
        margin-top: 15px;
        text-transform: uppercase;
        letter-spacing: 2px;
    }

    /* Responsive */
    @media (max-width: 600px) {
        .athlete-name {
            font-size: 2rem;
        }
        
        .day-number {
            font-size: 2rem;
        }
        
        .day-focus {
            font-size: 0.9rem;
        }

        .container {
            padding: 15px;
        }

        .header {
            padding: 20px;
        }
    }
</style>
```

</head>
<body>
    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1 class="athlete-name">Álvaro Castillejo</h1>
            <p class="program-title">Programa de Recuperación — 12 Días</p>

```
        <div class="medical-note">
            <strong>⚠ RECUPERACIÓN:</strong> Posible tendinitis supraespinosa con posible afectación al codo. Programa shoulder-friendly con trabajo de rehab integrado.
        </div>

        <div class="progress-bar-container">
            <div class="progress-bar">
                DÍAS 1-5
            </div>
            <span class="progress-text">5/12 SESIONES</span>
        </div>
    </header>

    <!-- Day 1 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 1</div>
            <div class="day-focus">Leg Day (Quads) + Core</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>8' BikeErg (Every minute 20'' sprint)</li>
                    <li>8' Hip & Ankle mobility</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – Back Squat</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 90'' for 12 minutes</div>
                <ul class="exercise-list">
                    <li>Sets 1–4: 6 reps @ RPE 6</li>
                    <li>Sets 5–8: 3 reps @ RPE 8</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Leg Press (Prensa)</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>2 × 12 (light)</li>
                    <li>4 × 6 @ RPE 8</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">3 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>20 DB Lunges</li>
                    <li>45'' Wall Sit</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Core – 2× Tabata</h3>
            <div class="exercise-block core-work">
                <ul class="exercise-list">
                    <li>Hollow rocks</li>
                    <li>Dead bugs</li>
                    <li>Russian twists</li>
                    <li>V-ups</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab (Light)</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">2 Rounds:</div>
                <ul class="exercise-list">
                    <li>20 Banded External Rotations</li>
                    <li>15 Scapular Clocks (each side)</li>
                    <li>20 Band Pull-Aparts</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 2 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 2</div>
            <div class="day-focus">Upper Body (Horizontal) + Rehab</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up</h3>
            <div class="exercise-block">
                <div class="exercise-header">3 Rounds:</div>
                <ul class="exercise-list">
                    <li>Band pull-aparts x 20</li>
                    <li>ER/IR with band x 20</li>
                    <li>Scap push-ups × 12</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength</h3>
            <div class="exercise-block">
                <div class="exercise-header">21-18-15-12 (adding weight each round)</div>
                <ul class="exercise-list">
                    <li>Dumbbell bench press</li>
                    <li>+ Bent-Over KB Row (Neutral Grip) same reps</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>8 Chest-Supported Row (Heavy but controlled)</li>
                    <li>16 Cable Chest Fly (Low angle, light tension)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">3 Sets</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>12 Bench Dips (Stop if anterior shoulder discomfort)</li>
                    <li>12 Ring Rows (Feet further back if needed)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Arms</h3>
            <div class="exercise-block">
                <div class="exercise-header">3 Sets:</div>
                <ul class="exercise-list">
                    <li>21 Biceps curls (empty bar)</li>
                    <li>Max Face Pulls</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">3 Rounds:</div>
                <ul class="exercise-list">
                    <li>15 Prone Y raises</li>
                    <li>15 Prone T raises</li>
                    <li>10 Isometric ER holds @ 90° for 20''</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 3 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 3</div>
            <div class="day-focus">Conditioning + Shoulder Recovery</div>
        </div>

        <div class="section">
            <h3 class="section-title">Conditioning – 15' AMRAP</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>500 m Row</li>
                    <li>15 Goblet Squats</li>
                    <li>10 Goblet Step-ups</li>
                    <li>5 Burpees</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Recovery (Therapeutic)</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">4 Sets:</div>
                <ul class="exercise-list">
                    <li>20 Banded Scapular Retractions</li>
                    <li>12 Controlled Front Raise (thumbs up, 0–70° only)</li>
                    <li>20 Band Pull-Aparts</li>
                    <li>10 DB Push Press (very light, technique only)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Core – 3 Sets</h3>
            <div class="exercise-block core-work">
                <ul class="exercise-list">
                    <li>20 Sit-ups</li>
                    <li>40 Flutter Kicks</li>
                    <li>20 Hollow Rock</li>
                    <li>40 Russian Twists</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 4 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 4</div>
            <div class="day-focus">Deadlifts + Explosive Work</div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – Deadlifts</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 90'' for 12 minutes: build to heavy 4 reps</div>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Romanian Deadlift</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>4 × 8 @ 50% of DL</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>10 Hip Thrusts</li>
                    <li>10 Kang Squats</li>
                    <li>10/10 Leg Curl</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Power Work</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 2' for 12 min</div>
                <ul class="exercise-list">
                    <li>10 Hang Cleans 40kg / or x2 Dumbbell (avoids shoulder catch stress)</li>
                    <li>16 Box Jumps / or Broad Jumps</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">2 Sets:</div>
                <ul class="exercise-list">
                    <li>15 Serratus Wall Slides</li>
                    <li>12 Band External Rotations</li>
                    <li>10 Scapular Pull-Ups</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 5 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 5</div>
            <div class="day-focus">Full Body Strength + Conditioning</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up – Tabata</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>Goblet Squats</li>
                    <li>Double/Single Unders</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – EMOM 16'</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>Odd: 3 Front Squats @ RPE 6</li>
                    <li>Even: 6 Back Squats (same weight)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>12 Barbell Bent-Over Row</li>
                    <li>8/8 One-Arm DB Bench (neutral grip)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Arms</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>12 Barbell Curls</li>
                    <li>30 Banded Triceps Extensions</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Conditioning – 15' EMOM</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>1 – 18 Row Calories</li>
                    <li>2 – 200 m Run</li>
                    <li>3 – Rest</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <ul class="exercise-list">
                    <li>3 × 12 Scapular Wall Holds (press forearms gently into wall)</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Footer -->
    <footer class="footer">
        <p>Programa diseñado para recuperación de hombro</p>
        <p>CrossFit Vallecas | Coach Asmil</p>
        <div class="footer-badge">Parte 1 de 2 — Continúa en Parte 2</div>
    </footer>
</div>
```

</body>
</html># -lvaro-c<!DOCTYPE html>

<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Álvaro Castillejo | Programa Recuperación | Parte 1/2</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@400;600;700&family=Roboto+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Military Spanish Colors */
            --military-dark: #1a1f16;
            --military-olive: #3d4a2c;
            --military-green: #4a5d3a;
            --military-earth: #5c4f3c;
            --military-gold: #d4af37;
            --military-gold-dark: #b8911f;
            --spanish-red: #c60b1e;
            --text-primary: #e8e6e1;
            --text-secondary: #a8a598;
            --text-muted: #6b6b5a;
            --border-color: #4a5d3a;
            --shadow-color: rgba(0, 0, 0, 0.6);
        }

```
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }

    body {
        font-family: 'Roboto Mono', monospace;
        background: linear-gradient(135deg, var(--military-dark) 0%, #0f1410 50%, var(--military-dark) 100%);
        color: var(--text-primary);
        line-height: 1.6;
        min-height: 100vh;
        overflow-x: hidden;
        position: relative;
    }

    /* Subtle military pattern overlay */
    body::before {
        content: '';
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-image: 
            repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(77, 93, 58, 0.03) 10px, rgba(77, 93, 58, 0.03) 20px),
            repeating-linear-gradient(-45deg, transparent, transparent 10px, rgba(77, 93, 58, 0.03) 10px, rgba(77, 93, 58, 0.03) 20px);
        pointer-events: none;
        z-index: 0;
    }

    .container {
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
        position: relative;
        z-index: 1;
    }

    /* Header Section */
    .header {
        background: linear-gradient(135deg, var(--military-olive), var(--military-green));
        border: 2px solid var(--military-gold);
        border-radius: 0;
        padding: 30px;
        margin-bottom: 30px;
        box-shadow: 
            0 8px 16px var(--shadow-color),
            inset 0 1px 0 rgba(255, 255, 255, 0.1);
        position: relative;
        overflow: hidden;
        animation: slideDown 0.8s ease-out;
    }

    .header::before {
        content: '';
        position: absolute;
        top: 0;
        left: -100%;
        width: 200%;
        height: 100%;
        background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.1), transparent);
        animation: shine 3s infinite;
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @keyframes shine {
        0%, 100% { transform: translateX(-100%); }
        50% { transform: translateX(100%); }
    }

    .athlete-name {
        font-family: 'Oswald', sans-serif;
        font-size: 2.8rem;
        font-weight: 700;
        color: var(--military-gold);
        text-transform: uppercase;
        letter-spacing: 3px;
        margin-bottom: 10px;
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
    }

    .program-title {
        font-family: 'Oswald', sans-serif;
        font-size: 1.2rem;
        color: var(--text-secondary);
        text-transform: uppercase;
        letter-spacing: 2px;
        margin-bottom: 20px;
    }

    .medical-note {
        background: rgba(198, 11, 30, 0.15);
        border-left: 4px solid var(--spanish-red);
        padding: 15px;
        border-radius: 4px;
        font-size: 0.9rem;
        color: var(--text-primary);
        margin-bottom: 15px;
    }

    .medical-note strong {
        color: var(--spanish-red);
        font-weight: 700;
    }

    .progress-bar-container {
        background: rgba(0, 0, 0, 0.3);
        border-radius: 20px;
        height: 30px;
        overflow: hidden;
        position: relative;
        margin-top: 20px;
    }

    .progress-bar {
        background: linear-gradient(90deg, var(--military-gold-dark), var(--military-gold));
        height: 100%;
        width: 41.67%; /* 5 out of 12 days */
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: 700;
        font-size: 0.85rem;
        color: var(--military-dark);
        position: relative;
        animation: progressLoad 1.5s ease-out;
    }

    @keyframes progressLoad {
        from { width: 0; }
        to { width: 41.67%; }
    }

    .progress-text {
        position: absolute;
        right: 15px;
        top: 50%;
        transform: translateY(-50%);
        font-size: 0.8rem;
        color: var(--text-muted);
        font-weight: 700;
    }

    /* Day Cards */
    .day-card {
        background: linear-gradient(135deg, rgba(61, 74, 44, 0.4), rgba(47, 59, 28, 0.4));
        border: 1px solid var(--border-color);
        border-left: 4px solid var(--military-gold);
        padding: 25px;
        margin-bottom: 25px;
        border-radius: 8px;
        box-shadow: 0 6px 12px var(--shadow-color);
        backdrop-filter: blur(10px);
        animation: fadeInUp 0.6s ease-out backwards;
        position: relative;
        overflow: hidden;
    }

    .day-card:nth-child(1) { animation-delay: 0.1s; }
    .day-card:nth-child(2) { animation-delay: 0.2s; }
    .day-card:nth-child(3) { animation-delay: 0.3s; }
    .day-card:nth-child(4) { animation-delay: 0.4s; }
    .day-card:nth-child(5) { animation-delay: 0.5s; }

    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(30px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .day-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 20px;
        padding-bottom: 15px;
        border-bottom: 2px solid var(--border-color);
    }

    .day-number {
        font-family: 'Oswald', sans-serif;
        font-size: 2.5rem;
        font-weight: 700;
        color: var(--military-gold);
        text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.8);
    }

    .day-focus {
        font-family: 'Oswald', sans-serif;
        font-size: 1.1rem;
        color: var(--text-secondary);
        text-transform: uppercase;
        text-align: right;
        letter-spacing: 1px;
    }

    .section {
        margin-bottom: 20px;
    }

    .section-title {
        font-family: 'Oswald', sans-serif;
        font-size: 1.3rem;
        color: var(--military-gold);
        text-transform: uppercase;
        margin-bottom: 12px;
        letter-spacing: 1px;
        display: inline-block;
        position: relative;
        padding-left: 15px;
    }

    .section-title::before {
        content: '▸';
        position: absolute;
        left: 0;
        color: var(--spanish-red);
    }

    .exercise-block {
        background: rgba(0, 0, 0, 0.25);
        padding: 15px;
        margin-bottom: 12px;
        border-radius: 4px;
        border-left: 3px solid var(--military-earth);
    }

    .exercise-header {
        font-weight: 700;
        color: var(--text-primary);
        margin-bottom: 8px;
        font-size: 1rem;
    }

    .exercise-list {
        list-style: none;
        padding-left: 0;
    }

    .exercise-list li {
        padding: 6px 0;
        padding-left: 20px;
        position: relative;
        color: var(--text-secondary);
        font-size: 0.95rem;
    }

    .exercise-list li::before {
        content: '•';
        position: absolute;
        left: 5px;
        color: var(--military-gold);
        font-weight: bold;
    }

    .superset {
        background: rgba(212, 175, 55, 0.1);
        border-left-color: var(--military-gold);
    }

    .rehab {
        background: rgba(198, 11, 30, 0.1);
        border-left-color: var(--spanish-red);
    }

    .core-work {
        background: rgba(74, 93, 58, 0.15);
        border-left-color: var(--military-green);
    }

    /* Footer */
    .footer {
        text-align: center;
        padding: 30px;
        margin-top: 40px;
        border-top: 1px solid var(--border-color);
        color: var(--text-muted);
        font-size: 0.85rem;
    }

    .footer-badge {
        display: inline-block;
        padding: 10px 20px;
        background: linear-gradient(135deg, var(--military-olive), var(--military-green));
        border: 1px solid var(--military-gold);
        border-radius: 4px;
        color: var(--military-gold);
        font-weight: 700;
        margin-top: 15px;
        text-transform: uppercase;
        letter-spacing: 2px;
    }

    /* Responsive */
    @media (max-width: 600px) {
        .athlete-name {
            font-size: 2rem;
        }
        
        .day-number {
            font-size: 2rem;
        }
        
        .day-focus {
            font-size: 0.9rem;
        }

        .container {
            padding: 15px;
        }

        .header {
            padding: 20px;
        }
    }
</style>
```

</head>
<body>
    <div class="container">
        <!-- Header -->
        <header class="header">
            <h1 class="athlete-name">Álvaro Castillejo</h1>
            <p class="program-title">Programa de Recuperación — 12 Días</p>

```
        <div class="medical-note">
            <strong>⚠ RECUPERACIÓN:</strong> Posible tendinitis supraespinosa con posible afectación al codo. Programa shoulder-friendly con trabajo de rehab integrado.
        </div>

        <div class="progress-bar-container">
            <div class="progress-bar">
                DÍAS 1-5
            </div>
            <span class="progress-text">5/12 SESIONES</span>
        </div>
    </header>

    <!-- Day 1 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 1</div>
            <div class="day-focus">Leg Day (Quads) + Core</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>8' BikeErg (Every minute 20'' sprint)</li>
                    <li>8' Hip & Ankle mobility</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – Back Squat</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 90'' for 12 minutes</div>
                <ul class="exercise-list">
                    <li>Sets 1–4: 6 reps @ RPE 6</li>
                    <li>Sets 5–8: 3 reps @ RPE 8</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Leg Press (Prensa)</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>2 × 12 (light)</li>
                    <li>4 × 6 @ RPE 8</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">3 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>20 DB Lunges</li>
                    <li>45'' Wall Sit</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Core – 2× Tabata</h3>
            <div class="exercise-block core-work">
                <ul class="exercise-list">
                    <li>Hollow rocks</li>
                    <li>Dead bugs</li>
                    <li>Russian twists</li>
                    <li>V-ups</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab (Light)</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">2 Rounds:</div>
                <ul class="exercise-list">
                    <li>20 Banded External Rotations</li>
                    <li>15 Scapular Clocks (each side)</li>
                    <li>20 Band Pull-Aparts</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 2 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 2</div>
            <div class="day-focus">Upper Body (Horizontal) + Rehab</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up</h3>
            <div class="exercise-block">
                <div class="exercise-header">3 Rounds:</div>
                <ul class="exercise-list">
                    <li>Band pull-aparts x 20</li>
                    <li>ER/IR with band x 20</li>
                    <li>Scap push-ups × 12</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength</h3>
            <div class="exercise-block">
                <div class="exercise-header">21-18-15-12 (adding weight each round)</div>
                <ul class="exercise-list">
                    <li>Dumbbell bench press</li>
                    <li>+ Bent-Over KB Row (Neutral Grip) same reps</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>8 Chest-Supported Row (Heavy but controlled)</li>
                    <li>16 Cable Chest Fly (Low angle, light tension)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">3 Sets</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>12 Bench Dips (Stop if anterior shoulder discomfort)</li>
                    <li>12 Ring Rows (Feet further back if needed)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Arms</h3>
            <div class="exercise-block">
                <div class="exercise-header">3 Sets:</div>
                <ul class="exercise-list">
                    <li>21 Biceps curls (empty bar)</li>
                    <li>Max Face Pulls</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">3 Rounds:</div>
                <ul class="exercise-list">
                    <li>15 Prone Y raises</li>
                    <li>15 Prone T raises</li>
                    <li>10 Isometric ER holds @ 90° for 20''</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 3 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 3</div>
            <div class="day-focus">Conditioning + Shoulder Recovery</div>
        </div>

        <div class="section">
            <h3 class="section-title">Conditioning – 15' AMRAP</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>500 m Row</li>
                    <li>15 Goblet Squats</li>
                    <li>10 Goblet Step-ups</li>
                    <li>5 Burpees</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Recovery (Therapeutic)</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">4 Sets:</div>
                <ul class="exercise-list">
                    <li>20 Banded Scapular Retractions</li>
                    <li>12 Controlled Front Raise (thumbs up, 0–70° only)</li>
                    <li>20 Band Pull-Aparts</li>
                    <li>10 DB Push Press (very light, technique only)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Core – 3 Sets</h3>
            <div class="exercise-block core-work">
                <ul class="exercise-list">
                    <li>20 Sit-ups</li>
                    <li>40 Flutter Kicks</li>
                    <li>20 Hollow Rock</li>
                    <li>40 Russian Twists</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 4 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 4</div>
            <div class="day-focus">Deadlifts + Explosive Work</div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – Deadlifts</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 90'' for 12 minutes: build to heavy 4 reps</div>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Romanian Deadlift</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>4 × 8 @ 50% of DL</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>10 Hip Thrusts</li>
                    <li>10 Kang Squats</li>
                    <li>10/10 Leg Curl</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Power Work</h3>
            <div class="exercise-block">
                <div class="exercise-header">Every 2' for 12 min</div>
                <ul class="exercise-list">
                    <li>10 Hang Cleans 40kg / or x2 Dumbbell (avoids shoulder catch stress)</li>
                    <li>16 Box Jumps / or Broad Jumps</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <div class="exercise-header">2 Sets:</div>
                <ul class="exercise-list">
                    <li>15 Serratus Wall Slides</li>
                    <li>12 Band External Rotations</li>
                    <li>10 Scapular Pull-Ups</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Day 5 -->
    <article class="day-card">
        <div class="day-header">
            <div class="day-number">DÍA 5</div>
            <div class="day-focus">Full Body Strength + Conditioning</div>
        </div>

        <div class="section">
            <h3 class="section-title">Warm Up – Tabata</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>Goblet Squats</li>
                    <li>Double/Single Unders</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Strength – EMOM 16'</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>Odd: 3 Front Squats @ RPE 6</li>
                    <li>Even: 6 Back Squats (same weight)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">4 Super Sets</h3>
            <div class="exercise-block superset">
                <ul class="exercise-list">
                    <li>12 Barbell Bent-Over Row</li>
                    <li>8/8 One-Arm DB Bench (neutral grip)</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Arms</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>12 Barbell Curls</li>
                    <li>30 Banded Triceps Extensions</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Conditioning – 15' EMOM</h3>
            <div class="exercise-block">
                <ul class="exercise-list">
                    <li>1 – 18 Row Calories</li>
                    <li>2 – 200 m Run</li>
                    <li>3 – Rest</li>
                </ul>
            </div>
        </div>

        <div class="section">
            <h3 class="section-title">Shoulder Rehab</h3>
            <div class="exercise-block rehab">
                <ul class="exercise-list">
                    <li>3 × 12 Scapular Wall Holds (press forearms gently into wall)</li>
                </ul>
            </div>
        </div>
    </article>

    <!-- Footer -->
    <footer class="footer">
        <p>Programa diseñado para recuperación de hombro</p>
        <p>CrossFit Vallecas | Coach Asmil</p>
        <div class="footer-badge">Parte 1 de 2 — Continúa en Parte 2</div>
    </footer>
</div>
```

</body>
</html>astillejo
Planificación 
