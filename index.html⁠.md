<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Happy Birthday Sweetheart Vedu 🥰</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 0;  
            background: linear-gradient(to bottom, #ffe4e1, #ffb6c1);  
            font-family: 'Arial', sans-serif;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            height: 100vh;  
            color: #333;  
            text-align: center;  
        }  
        .card {  
            background: white;  
            padding: 30px;  
            border-radius: 20px;  
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);  
            max-width: 400px;  
            width: 90%;  
        }  
        .pov-text {  
            font-size: 14px;  
            color: #777;  
            text-transform: lowercase;  
            font-style: italic;  
            margin-bottom: 5px;  
        }  
        h1 {   
            color: #ff69b4;   
            margin-top: 5px;  
            font-size: 28px;  
        }  
        p.intro {  
            font-size: 16px;  
            color: #666;  
            margin-bottom: 20px;  
        }  
        button {  
            background-color: #ff69b4;  
            color: white;  
            border: none;  
            padding: 12px 24px;  
            font-size: 16px;  
            border-radius: 25px;  
            cursor: pointer;  
            transition: 0.3s;  
            font-weight: bold;  
            box-shadow: 0 4px 10px rgba(255, 105, 180, 0.4);  
        }  
        button:hover {   
            background-color: #ff1493;   
            transform: scale(1.05);  
        }  
        .hidden-message {  
            display: none;  
            margin-top: 25px;  
            font-size: 18px;  
            line-height: 1.6;  
            color: #555;  
            border-top: 1px dashed #ffb6c1;  
            padding-top: 20px;  
            animation: fadeIn 1s ease-in-out;  
        }  
        @keyframes fadeIn {  
            from { opacity: 0; transform: translateY(10px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
    </style>  
</head>  
<body>  
  
    <div class="card">  
        <div class="pov-text">pov: it's her birthday</div>  
        <h1>sweetheart vedu🥰</h1>  
        <p class="intro">It's your special day. I made something just for you. ❤️</p>  
          
        <button onclick="revealMessage()">Click to Open My Gift 🎁</button>  
          
        <div id="message" class="hidden-message">  
            <p><strong>Happy Birthday!</strong> To someone who truly makes the world feel a little brighter just by being in it. ✨</p>  
            <p>Your smile lifts moods, and your presence feels safe and warm. I hope this year brings you everything your heart desires!</p>  
        </div>  
    </div>  
  
    <audio id="bg-music" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" loop></audio>  
  
    <script>  
        function revealMessage() {  
            var msg = document.getElementById("message");  
            var music = document.getElementById("bg-music");  
              
            // Message ko screen par smooth dikhane ke liye  
            msg.style.display = "block";  
              
            // Music play karne ke liye  
            music.play().catch(function(error) {  
                console.log("Music play blocked by browser, requires user interaction first.");  
            });  
        }  
    </script>  
</body>  
</html>  
