<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tug'ilgan kunimga taklifnomasiz!</title>
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #74b9ff, #a29bfe);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }
        .container {
            background: white;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 3px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 450px;
            width: 100%;
        }
        h2 { color: #6c5ce7; }
        .btn {
            background: #6c5ce7;
            color: white;
            border: none;
            padding: 12px 25px;
            font-size: 16px;
            border-radius: 25px;
            cursor: pointer;
            margin-top: 15px;
            width: 100%;
            transition: 0.3s;
        }
        .btn:hover { background: #5b4cc4; }
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: 20px;
        }
        .option-btn {
            background: #f1f2f6;
            border: 2px solid #ced6e0;
            padding: 12px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 15px;
            font-weight: bold;
        }
        .option-btn:hover { background: #dfe4ea; }
        
        /* CHIPTA USLUBI */
        .ticket {
            display: none;
            background: #fff;
            border: 3px dashed #6c5ce7;
            border-radius: 15px;
            padding: 20px;
            position: relative;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        .ticket-header {
            font-size: 22px;
            font-weight: bold;
            color: #ff7675;
            text-transform: uppercase;
            border-bottom: 2px solid #eee;
            padding-bottom: 10px;
        }
        .ticket-body {
            margin: 20px 0;
            font-size: 16px;
            line-height: 1.6;
        }
        .ticket-info {
            background: #f9f9f9;
            padding: 10px;
            border-radius: 8px;
            font-weight: bold;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<div class="container" id="quiz-box">
    <h2 id="question-title">Keling, o'yin o'ynaymiz! 🥳</h2>
    <p id="question-text">Chiptani qo'lga kiritish uchun savolga javob bering: Men eng yaxshi ko'radigan ovqat nima?</p>
    
    <div class="options" id="options-container">
        <!-- Variantlar Javascript orqali almashadi -->
    </div>
</div>

<div class="ticket" id="ticket-box">
    <div class="ticket-header">🎟️ VIP CHIPTA TAKLIFNOMA</div>
    <div class="ticket-body">
        <p><b>Tabriklayman!</b> Siz hamma savollarga to'g'ri javob berdingiz va tug'ilgan kunimga yo'llanma oldingiz!</p>
        <div class="ticket-info">
            📆 Sana: 12-iyun<br>
            ⏰ Vaqt: 18:00<br>
            📍 Joyi: "Xon saroy" restorani
        </div>
    </div>
    <p style="font-size: 12px; color: #aaa;">Shtrix-kod: ||||| | |||| ||| 2026</p>
</div>

<script>
    // Savollar va variantlar bazasi
    const quizData = [
        {
            q: "1-Savol: Mening eng yaxshi ko'rgan ovqatim nima?",
            a: ["Palov (Osh)", "Pitsa", "Lag'mon", "Fast-food"],
            correct: 0 // Palov to'g'ri
        },
        {
            q: "2-Savol: Men necha yoshga to'lyapman?",
            a: ["18 yosh", "20 yosh", "22 yosh", "25 yosh"],
            correct: 3 // 25 yosh to'g'ri
        },
        {
            q: "3-Savol: Bayramda "Dress-code" (kiyinish uslubi) qanaqa?",
            a: ["Sportcha", "Klassik / Elegant", "Farqi yo'q", "Faqat qora kiyim"],
            correct: 1 // Klassik to'g'ri
        }
    ];

    let currentQuestion = 0;

    function loadQuiz() {
        if(currentQuestion < quizData.length) {
            document.getElementById("question-text").innerText = quizData[currentQuestion].q;
            const optionsDiv = document.getElementById("options-container");
            optionsDiv.innerHTML = "";
            
            quizData[currentQuestion].a.forEach((option, index) => {
                const button = document.createElement("button");
                button.innerText = option;
                button.classList.add("option-btn");
                button.onclick = () => checkAnswer(index);
                optionsDiv.appendChild(button);
            });
        } else {
            // Hamma savol tugasa chiptani ko'rsatish
            document.getElementById("quiz-box").style.display = "none";
            document.getElementById("ticket-box").style.display = "block";
        }
    }

    function checkAnswer(selectedIndex) {
        if(selectedIndex === quizData[currentQuestion].correct) {
            alert("To'g'ri! 🎉 Keyingi savolga o'tamiz.");
            currentQuestion++;
            loadQuiz();
        } else {
            alert("Noto'g'ri! ❌ Qaytadan urinib ko'ring.");
        }
    }

    // O'yinni boshlash
    loadQuiz();
</script>

</body>
</html>
