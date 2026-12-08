
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I'm Sorry ❤️</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #FAEEE6;
            overflow: hidden;
        }

        #content {
            background-color: #FFC0CB;
            border-radius: 12px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.2);
            padding: 30px;
            text-align: center;
            width: 80%;
            max-width: 400px;
            z-index: 2;
        }

        h2 {
            color: #8B3A50;
        }

        p {
            color: #663344;
            line-height: 1.5;
        }

        #yesButton, #noButton {
            font-size: 20px;
            border-radius: 12px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.2);
            transition: 0.3s;
            padding: 15px;
            border: none;
            cursor: pointer;
            margin: 10px;
        }

        #yesButton {
            background-color: #4CAF50;
            color: white;
        }

        #noButton {
            background-color: #f44336;
            color: white;
        }

        #noButton:disabled {
            background-color: #ddd;
            color: #666;
            box-shadow: none;
        }

        #yesButton:hover, #noButton:hover {
            box-shadow: 0 12px 20px rgba(0,0,0,0.24);
        }

        .heart {
            position: fixed;
            top: -100px;
            width: 50px;
            height: 50px;
            background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 29.6'><path fill='%23FF0000' d='M16 29.6C-4 17 0 5 7 3c4-1 7 2 9 6 2-4 5-7 9-6 7 2 11 14-9 26z'/></svg>");
            background-size: contain;
            background-repeat: no-repeat;
            animation: fall 4s linear infinite;
            pointer-events: none;
            z-index: 1;
        }

        @keyframes fall {
            0% {
                transform: translateY(-100vh) rotate(0deg);
            }
            100% {
                transform: translateY(110vh) rotate(360deg);
            }
        }

        #message {
            display: none;
            margin-top: 20px;
            font-size: 16px;
        }
    </style>
</head>

<body>

    <div id="content">
        <h2 id="question">I'm really sorry. Can you forgive me? 🥺</h2>

        <p id="description">
            I know I made mistakes, and I sincerely regret my actions.
            I never wanted to hurt you. I hope you can give me a chance
            to make things right.
        </p>

        <button id="yesButton">YES ❤️</button>
        <button id="noButton">NO 💔</button>

        <p id="message"></p>
    </div>

    <script>
        var noClickCount = 0;

        document.getElementById('noButton').addEventListener('click', function() {

            noClickCount++;

            var yesButton = document.getElementById('yesButton');
            var message = document.getElementById('message');

            if (noClickCount == 1) {
                yesButton.style.fontSize = '30px';

            } else if (noClickCount == 2) {
                this.style.fontSize = '12px';
                yesButton.style.fontSize = '40px';

            } else if (noClickCount == 3) {
                yesButton.style.fontSize = '55px';
                this.style.fontSize = '8px';

            } else if (noClickCount >= 4 && noClickCount < 10) {
                this.style.position = 'fixed';
                this.style.left = Math.random() * (window.innerWidth - this.offsetWidth) + 'px';
                this.style.top = Math.random() * (window.innerHeight - this.offsetHeight) + 'px';

            } else if (noClickCount >= 10 && noClickCount < 15) {
                this.style.position = 'fixed';
                this.style.left = Math.random() * (window.innerWidth - this.offsetWidth) + 'px';
                this.style.top = Math.random() * (window.innerHeight - this.offsetHeight) + 'px';

                message.style.display = 'block';
                message.innerText = 'Please hear me out. 🥺';

            } else if (noClickCount >= 15) {
                message.style.display = 'block';
                message.innerText = 'I understand. I will respect your decision. ❤️';
                this.disabled = true;
            }
        });

        document.getElementById('yesButton').addEventListener('click', function() {

            document.getElementById('question').innerText =
                'Thank you for hearing me out. ❤️';

            document.getElementById('description').innerText =
                'I know that saying sorry cannot change what happened. ' +
                'I just want you to know that I am genuinely sorry. ' +
                'I acknowledge my mistakes, and I will do my best to learn from them.';

            document.getElementById('message').style.display = 'block';

            document.getElementById('message').innerHTML =
                '<strong>I hope we can be okay again. Take care always. ❤️</strong>';

            document.getElementById('yesButton').style.display = 'none';
            document.getElementById('noButton').style.display = 'none';

            for (var i = 0; i < 100; i++) {
                var heart = document.createElement('div');

                heart.className = 'heart';
                heart.style.left = Math.random() * window.innerWidth + 'px';
                heart.style.animationDuration = (Math.random() * 2 + 3) + 's';
                heart.style.animationDelay = Math.random() * 2 + 's';

                document.body.appendChild(heart);
            }
        });
    </script>

</body>
</html>
