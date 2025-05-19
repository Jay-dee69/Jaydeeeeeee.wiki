    <!DOCTYPE html>
    <html>
    <head>
    <title>Basic Pong HTML Game</title>
    <meta charset="UTF-8">
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
    <style>
        html, body {
    height: 100%;
    margin: 0;
    font-family: 'Press Start 2P', monospace !important;
}


        body {
    background: url('https://i.ytimg.com/vi/pDhXxZMiQ3Y/maxresdefault.jpg') no-repeat center center fixed;
    background-size: cover;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    font-family: monospace;
}


        canvas {
        display: none;
        }


        .button-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: grey; /* Change text color to grey */
    background-color: rgba(0, 0, 0, 0.8); /* Set background to black */
}




        .button-container button {
        padding: 10px 30px;
        font-size: 24px;
        margin: 15px;
        background-color: transparent;
        color: white;
        border: 3px solid white;
        border-radius: 10px;
        font-family: monospace;
        font-weight: bold;
        letter-spacing: 2px;
        cursor: pointer;
        transition: all 0.3s ease;
        }


        .button-container button {
  font-family: 'Press Start 2P', monospace;
}




        #restartBtn {
    display: none;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 9999;
    background-color: rgba(0, 0, 0, 0.8);
    padding: 40px;
    border-radius: 10px;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}




    .options-container {
    margin-top: 50px;
    color: grey; /* Change text color to grey */
    font-family: monospace;
    text-align: center;
    background-color: rgba(0, 0, 0, 0.8); /* Set background to black */
    padding: 20px; /* Optional: Add padding to space out elements inside */
    border-radius: 10px; /* Optional: Make edges rounded */
}


        .options-container label {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    font-size: 24px;
    color: grey; /* Set text color to grey */
}


        .options-container input[type="checkbox"] {
    width: 25px;
    height: 25px;
    accent-color: #ccc; /* Optional: Change checkbox color */
}


        .options-container .options-label {
        margin-top: 20px;
        font-size: 24px;
        font-weight: bold;
        }


        .options-container .lifetime {
        margin-top: 20px;
        font-size: 16px;
        }


        .options-container .lifetime span {
        text-decoration: underline;
        cursor: pointer;
        }


        .win-message {
        color: white;
        font-size: 36px;
        background-color: rgba(0, 0, 0, 0.8);
        font-weight: bold;
        text-align: center;
        }


        .flash {
        animation: flashAnimation 0.2s ease-in-out;
        }


        @keyframes flashAnimation {
        0% { background-color: white; }
        50% { background-color: transparent; }
        100% { background-color: white; }
        }


        #pauseContainer {
        position: absolute;
        top: 20px;
        right: 20px;
        z-index: 10;
        display: none;
        }


        #pauseBtn {
        padding: 10px 20px;
        font-size: 18px;
        }


        #scoreBoard {
        position: absolute;
        top: 10px;
        left: 50%;
        transform: translateX(-50%);
        font-size: 28px;
        color: #00ffcc;
        font-weight: bold;
        background-color: rgba(0, 0, 0, 0.7);
        padding: 10px 20px;
        border: 2px solid #00ffcc;
        border-radius: 10px;
        z-index: 100;
        }


        #welcomeScreen {
        display: none;
        flex-direction: column;
        color: white;
        text-align: center;
        background-color: rgba(0, 0, 0, 0.7);
        font-size: 36px;
        font-weight: bold;
        }


        #gameManual {
        display: none;
        flex-direction: column;
        color: white;
        text-align: center;
        font-size: 20px;
        background-color: rgba(0, 0, 0, 0.7);
        max-width: 700px;
        margin: 0 auto;
        }


        #gameManual h1 {
        font-size: 36px;
        margin-bottom: 20px;
        }


        /* Pause Menu */
        #pauseMenu {
        display: none;
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background-color: rgba(0, 0, 0, 0.8);
        padding: 30px;
        border: 2px solid white;
        border-radius: 10px;
        z-index: 200;
        }


        #pauseMenu button {
        margin: 10px;
        }
    </style>
    </head>
    <body>


    <!-- 📘 Game Manual -->
    <div class="button-container" id="gameManual">
    <h1>HOW TO PLAY</h1>
    <p style="max-width: 600px; text-align: center; font-size: 20px;">
        Player 1 uses <strong>W</strong> and <strong>S</strong> to move up and down.<br>
        Player 2 uses <strong>↑</strong> and <strong>↓</strong> arrow keys.<br><br>
        Use the paddle to bounce the ball and score points.<br>
        First to reach the score limit wins!<br><br>
        Choose your mode to begin:
    </p>
    <button onclick="startFromManual()">Continue</button>
    </div>
   


    <!-- 🔥 Visible Highest Score -->
    <div id="scoreBoard">
    Highest Score: <strong id="visibleHighestScore">0</strong>
    </div>


    <!-- Game Mode Selection Screen -->
    <div class="button-container" id="modeSelection">
    <h1 style="color:white;">Select Game Mode</h1>
    <button id="onePlayerBtn">(1) ONE PLAYER</button>
    <button id="twoPlayerBtn">(2) TWO PLAYERS</button>
    <div class="options-container">
        <label><input type="checkbox" id="soundToggle"> SOUND</label>
        <div class="options-label">OPTIONS</div>
        <div class="lifetime">
        SINGLE PLAYER LIFETIME WINS: 0 OF 2 <span onclick="alert('Reset wins clicked!')">(reset)</span>
        </div>
    </div>
    </div>


    <!-- 👋 Welcome Screen -->
    <div class="button-container" id="welcomeScreen">
    <h1 id="welcomeMessage">Welcome!</h1>
    </div>


    <!-- Difficulty Selection Screen -->
    <div class="button-container" id="difficultySelection" style="display:none;">
    <h1 style="color:white;">Select Difficulty</h1>
    <button onclick="selectDifficulty('easy')">(E) EASY</button>
    <button onclick="selectDifficulty('medium')">(M) MEDIUM</button>
    <button onclick="selectDifficulty('hard')">(H) HARD</button>
    </div>


    <!-- Pause/Resume button -->
    <div class="button-container" id="pauseContainer">
    <button id="pauseBtn">Pause</button>
    </div>


    <!-- Pause Menu -->
    <div class="button-container" id="pauseMenu">
    <h1 style="color: white;">Paused</h1>
    <button onclick="resumeGame()">Resume</button>
    <button onclick="restartGame()">Restart</button>
    <button onclick="exitToMainMenu()">Exit to Menu</button>
    </div>


    <!-- Restart button -->
    <div class="button-container" id="restartBtn">
    <h1 style="color:white;">Game Over</h1>
    <button id="restartGameBtn">Restart Game</button>
    </div>


    <canvas width="750" height="585" id="game"></canvas>


    <script>
    window.onload = function () {
    document.getElementById('gameManual').style.display = 'flex';
    document.getElementById('modeSelection').style.display = 'none';
    };


    function startFromManual() {
    document.getElementById('gameManual').style.display = 'none';
    document.getElementById('modeSelection').style.display = 'flex';
    }


    const canvas = document.getElementById('game');
    const context = canvas.getContext('2d');
    const grid = 15;
    const paddleHeight = grid * 5;
    const maxPaddleY = canvas.height - grid - paddleHeight;


    var paddleSpeed = 6;
    var ballSpeed = 7;
    var gameMode = '';
    let scoreLimit = 10;


    let leftScore = 0;
    let rightScore = 0;
    let highestScore = localStorage.getItem('pongHighestScore') || 0;
    let initialBallSpeed = ballSpeed;
    let isPaused = false;
    let animationId;


    document.getElementById('visibleHighestScore').innerText = highestScore;


    const leftPaddle = { x: grid * 2, y: canvas.height / 2 - paddleHeight / 2, width: grid, height: paddleHeight, dy: 0 };
    const rightPaddle = { x: canvas.width - grid * 3, y: canvas.height / 2 - paddleHeight / 2, width: grid, height: paddleHeight, dy: 0 };
    const ball = { x: canvas.width / 2, y: canvas.height / 2, width: grid, height: grid, resetting: false, dx: ballSpeed, dy: -ballSpeed };


    function flashEffect() {
    document.body.classList.add('flash');
    setTimeout(() => document.body.classList.remove('flash'), 200);
    }


    function collides(obj1, obj2) {
    return obj1.x < obj2.x + obj2.width &&
            obj1.x + obj1.width > obj2.x &&
            obj1.y < obj2.y + obj2.height &&
            obj1.y + obj1.height > obj2.y;
    }


    function paddleBounce(paddle) {
    const paddleCenter = paddle.y + paddle.height / 2;
    const ballCenter = ball.y + ball.height / 2;
    const distanceFromCenter = ballCenter - paddleCenter;
    const normalized = distanceFromCenter / (paddle.height / 2);
    const maxBounceAngle = Math.PI / 4;
    const bounceAngle = normalized * maxBounceAngle;
    const speed = Math.sqrt(ball.dx * ball.dx + ball.dy * ball.dy);
    ball.dx = (paddle === leftPaddle ? 1 : -1) * speed * Math.cos(bounceAngle);
    ball.dy = speed * Math.sin(bounceAngle);
    }


    function updateHighestScore(score) {
    if (score > highestScore) {
        highestScore = score;
        localStorage.setItem('pongHighestScore', highestScore);
        document.getElementById('visibleHighestScore').innerText = highestScore;
    }
    }


    function loop() {
    if (isPaused) return;
    animationId = requestAnimationFrame(loop);
    context.clearRect(0, 0, canvas.width, canvas.height);


    leftPaddle.y += leftPaddle.dy;
    rightPaddle.y += rightPaddle.dy;


    leftPaddle.y = Math.max(grid, Math.min(leftPaddle.y, maxPaddleY));
    rightPaddle.y = Math.max(grid, Math.min(rightPaddle.y, maxPaddleY));


    context.fillStyle = 'white';
    context.fillRect(leftPaddle.x, leftPaddle.y, leftPaddle.width, leftPaddle.height);
    context.fillRect(rightPaddle.x, rightPaddle.y, rightPaddle.width, rightPaddle.height);


    ball.x += ball.dx;
    ball.y += ball.dy;


    if (ball.y < grid || ball.y + grid > canvas.height - grid) {
        ball.dy *= -1;
    }


    if ((ball.x < 0 || ball.x > canvas.width) && !ball.resetting) {
    ball.resetting = true;


    if (ball.x < 0) rightScore++;
    else leftScore++;


    flashEffect();
    updateHighestScore(Math.max(leftScore, rightScore));


    if (leftScore >= scoreLimit || rightScore >= scoreLimit) {
        showWinMessage("Game Over");
        return;
    }


    // Reset ball after short delay
    setTimeout(() => {
        ball.x = canvas.width / 2;
        ball.y = canvas.height / 2;


        // Restart with random direction
        let angle = (Math.random() * Math.PI / 2) - (Math.PI / 4); // -45 to +45 degrees
        let direction = ball.x < 0 ? 1 : -1;
        let speed = initialBallSpeed;


        ball.dx = direction * speed * Math.cos(angle);
        ball.dy = speed * Math.sin(angle);
        ball.resetting = false;
    }, 800);
}






    if (collides(ball, leftPaddle)) {
        ball.x = leftPaddle.x + leftPaddle.width;
        paddleBounce(leftPaddle);
    } else if (collides(ball, rightPaddle)) {
        ball.x = rightPaddle.x - ball.width;
        paddleBounce(rightPaddle);
    }


    context.fillRect(ball.x, ball.y, ball.width, ball.height);
    context.fillStyle = 'lightgrey';
    context.fillRect(0, 0, canvas.width, grid);
    context.fillRect(0, canvas.height - grid, canvas.width, canvas.height);


    for (let i = grid; i < canvas.height - grid; i += grid * 2) {
        context.fillRect(canvas.width / 2 - grid / 2, i, grid, grid);
    }


    if (gameMode === '1player') {
        rightPaddle.dy = ball.y < rightPaddle.y + rightPaddle.height / 2 ? -paddleSpeed :
                        ball.y > rightPaddle.y + rightPaddle.height / 2 ? paddleSpeed : 0;
    }


    context.font = '15px "Press Start 2P"';
    context.fillText(leftScore, canvas.width / 4, grid * 3);
    context.fillText(rightScore, 3 * canvas.width / 4, grid * 3);
    }


    function showWinMessage(message) {
    isPaused = true;
    cancelAnimationFrame(animationId);


    const restartContainer = document.getElementById('restartBtn');
    restartContainer.style.display = 'flex';
    restartContainer.querySelector('h1').textContent = message;
}




    document.addEventListener('keydown', function(e) {
    if (e.which === 38) rightPaddle.dy = -paddleSpeed;
    else if (e.which === 40) rightPaddle.dy = paddleSpeed;
    if (e.which === 87) leftPaddle.dy = -paddleSpeed;
    else if (e.which === 83) leftPaddle.dy = paddleSpeed;


    if (document.getElementById('difficultySelection').style.display === 'flex') {
        if (e.key === 'e') selectDifficulty('easy');
        if (e.key === 'm') selectDifficulty('medium');
        if (e.key === 'h') selectDifficulty('hard');
    }
    });


    document.addEventListener('keyup', function(e) {
    if ([38, 40].includes(e.which)) rightPaddle.dy = 0;
    if ([87, 83].includes(e.which)) leftPaddle.dy = 0;
    });


    document.getElementById('onePlayerBtn').addEventListener('click', function() {
    gameMode = '1player';
    startGame();
    });
    document.getElementById('twoPlayerBtn').addEventListener('click', function() {
    gameMode = '2player';
    startGame();
    });


    function startGame() {
    document.getElementById('modeSelection').style.display = 'none';
    const welcomeScreen = document.getElementById('welcomeScreen');
    const welcomeMessage = document.getElementById('welcomeMessage');
    welcomeMessage.textContent = gameMode === '1player' ? "Welcome, Player 1!" : "Welcome, Players!";
    welcomeScreen.style.display = 'flex';


    setTimeout(() => {
        welcomeScreen.style.display = 'none';
        document.getElementById('difficultySelection').style.display = 'flex';
    }, 2000);
    }


    function selectDifficulty(level) {
    document.getElementById('difficultySelection').style.display = 'none';
    canvas.style.display = 'block';
    document.getElementById('restartBtn').style.display = 'none';
    document.getElementById('pauseContainer').style.display = 'block';
    document.body.style.background = 'black';




    // 🔥 Change background to black when game starts
    document.body.style.background = 'black';


    if (level === 'easy') {
        paddleSpeed = 3;
        ballSpeed = 4;
        scoreLimit = 10;
    } else if (level === 'medium') {
        paddleSpeed = 4;
        ballSpeed =6;
        scoreLimit = 15;
    } else if (level === 'hard') {
        paddleSpeed = 6;
        ballSpeed = 7;
        scoreLimit = 20;
    }


    initialBallSpeed = ballSpeed;


    ball.dx = Math.random() > 0.5 ? ballSpeed : -ballSpeed;
    ball.dy = Math.random() > 0.5 ? ballSpeed : -ballSpeed;


    requestAnimationFrame(loop);
}






    document.getElementById('restartGameBtn').addEventListener('click', function() {
    location.reload();
    });


    document.getElementById('pauseBtn').addEventListener('click', function () {
    isPaused = !isPaused;
    this.textContent = isPaused ? "Resume" : "Pause";
    if (isPaused) {
        document.getElementById('pauseMenu').style.display = 'flex';
    } else {
        document.getElementById('pauseMenu').style.display = 'none';
        requestAnimationFrame(loop);
    }
    });


    // Pause menu handlers
    function resumeGame() {
    isPaused = false;
    document.getElementById('pauseBtn').textContent = 'Pause';
    document.getElementById('pauseMenu').style.display = 'none';
    requestAnimationFrame(loop);
    }


    function restartGame() {
    location.reload();
    }


    function exitToMainMenu() {
    location.reload();
    }
    </script>


    </body>
    </html>

