<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aventura Espacial - Simulador de Exploração</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>🚀 Aventura Espacial</h1>
            <p class="subtitle">Uma jornada através das estrelas</p>
        </header>
        <main>
            <section class="game-container">
                <div class="status-bar">
                    <div class="status-item">
                        <span class="status-label">Combustível:</span>
                        <div class="progress-bar">
                            <div id="fuel-bar" class="progress-fill"></div>
                        </div>
                        <span id="fuel-value">100%</span>
                    </div>
                    <div class="status-item">
                        <span class="status-label">Tripulação:</span>
                        <div class="progress-bar">
                            <div id="crew-bar" class="progress-fill"></div>
                        </div>
                        <span id="crew-value">100%</span>
                    </div>
                    <div class="status-item">
                        <span class="status-label">Dia:</span>
                        <span id="day-counter">1</span>
                    </div>
                </div>
                <div class="story-container">
                    <div id="story-text" class="story-text">
                        Bem-vindo, capitão! Você está no comando da nave Estelar Alpha, em uma missão para explorar o sistema Kepler-452. Sua jornada será cheia de desafios e decisões críticas. Boa sorte!
                    </div>
                    <div id="event-image" class="event-image"></div>
                </div>
                <div id="choices-container" class="choices-container">
                    <button id="start-btn" class="choice-btn">Iniciar Jornada</button>
                </div>
                <div class="inventory-container">
                    <h3>Inventário</h3>
                    <div id="inventory-list" class="inventory-list">
                        <p class="empty-inventory">Seu inventário está vazio</p>
                    </div>
                </div>
            </section>
            <section class="game-info">
                <div class="info-card">
                    <h3>Como Jogar</h3>
                    <p>Tome decisões estratégicas para sobreviver à sua jornada espacial. Cada escolha afeta seus recursos e pode levar a diferentes finais.</p>
                </div>
                <div class="info-card">
                    <h3>Objetivo</h3>
                    <p>Complete sua missão explorando o sistema Kepler-452 e retornando à Terra com recursos valiosos.</p>
                </div>
                <div class="info-card">
                    <h3>Dicas</h3>
                    <ul>
                        <li>Gerencie seus recursos com sabedoria</li>
                        <li>Alguns itens podem ser úteis em situações específicas</li>
                        <li>Eventos aleatórios podem mudar o rumo da sua jornada</li>
                    </ul>
                </div>
            </section>
        </main>
        <footer>
            <p>Simulador de Aventura Espacial - Projeto de Demonstração de Conceitos de Programação</p>
        </footer>
    </div>
    <div id="game-over-modal" class="modal hidden">
        <div class="modal-content">
            <h2 id="game-over-title">Fim de Jornada</h2>
            <p id="game-over-message"></p>
            <button id="restart-btn" class="choice-btn">Reiniciar</button>
        </div>
    </div>
    <script type="module" src="js/main.js"></script>
</body>
</html>
