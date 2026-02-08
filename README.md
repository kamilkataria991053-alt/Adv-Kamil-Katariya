<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Special Question...</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: #ffeef2;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            overflow: hidden;
        }

        h1 { color: #d63384; font-size: 2.5rem; margin-bottom: 20px; }

        .container { position: relative; width: 100%; max-width: 400px; }

        .buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 20px;
        }

        button {
            padding: 15px 30px;
            font-size: 1.2rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        #yesBtn { background-color: #ff4d6d; color: white; box-shadow: 0 4px 15px rgba(255, 77, 109, 0.4); }

        #noBtn {
            background-color: #adb5bd;
            color: white;
            position: absolute;
        }

        .gif-container img { width: 200px; border-radius: 15px; }
    </style>
</head>
<body>

    <div class="gif-container">
        <img id="mainGif" src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHp4Zmt6ZzRycXp4Zmt6ZzRycXp4Zmt6ZzRycXp4Zmt6ZzRycXp4JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1z/cLS1cfxvGOPVpf9g3y/giphy.gif" alt="Cute bear">
    </div>

    <h1 id="question">Will you be my Valentine? ❤️</h1>

    <div class="container">
        <div class="buttons">
            <button id="yesBtn">Yes!</button>
            <button id="noBtn">No</button>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const question = document.getElementById('question');
        const mainGif = document.getElementById('mainGif');

        // The "Runaway" logic
        noBtn.addEventListener('mouseover', () => {
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            
            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;
        });

        // The "Success" logic
        yesBtn.addEventListener('click', () => {
            question.innerHTML = "Yay! See you on the 14th! 😘";
            mainGif.src = "https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExbXN6ZzRycXp4Zmt6ZzRycXp4Zmt6ZzRycXp4Zmt6ZzRycXp4JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1z/G96zgIcQYvK92/giphy.gif";
            noBtn.style.display = 'none';
            yesBtn.style.transform = "scale(1.5)";
        });
    </script>
</body>
</html>
