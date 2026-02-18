<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Quiz Pokémon</title>
<style>
body {
    font-family: Arial, sans-serif;
    text-align: center;
    background: linear-gradient(to right, #ffcc00, #ff0000);
    color: white;
}

.quiz-box {
    background: white;
    color: black;
    width: 400px;
    margin: 50px auto;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 0 10px black;
}

button {
    display: block;
    margin: 10px auto;
    padding: 10px;
    width: 80%;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    background-color: #ff0000;
    color: white;
    font-weight: bold;
}

button:hover {
    background-color: #cc0000;
}

#result {
    font-weight: bold;
    margin-top: 15px;
}
</style>
</head>
<body>

<h1>🔥 Quiz Pokémon 🔥</h1>

<div class="quiz-box">
    <h2 id="question">Question ici</h2>
    <div id="answers"></div>
    <p id="result"></p>
</div>

<script>
const quiz = [
    {
        question: "Quel type est Pikachu ?",
        answers: ["Feu", "Eau", "Électrik", "Plante"],
        correct: 2
    },
    {
        question: "Quel Pokémon est un starter de type Feu ?",
        answers: ["Carapuce", "Bulbizarre", "Salamèche", "Pikachu"],
        correct: 2
    },
    {
        question: "Quel Pokémon est de type Eau ?",
        answers: ["Dracaufeu", "Carapuce", "Roucool", "Evoli"],
        correct: 1
    }
];

let currentQuestion = 0;
let score = 0;

function loadQuestion() {
    const questionData = quiz[currentQuestion];
    document.getElementById("question").textContent = questionData.question;
    const answersDiv = document.getElementById("answers");
    answersDiv.innerHTML = "";

    questionData.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.textContent = answer;
        button.onclick = () => checkAnswer(index);
        answersDiv.appendChild(button);
    });
}

function checkAnswer(index) {
    if (index === quiz[currentQuestion].correct) {
        score++;
        document.getElementById("result").textContent = "✅ Bonne réponse !";
    } else {
        document.getElementById("result").textContent = "❌ Mauvaise réponse !";
    }

    currentQuestion++;

    setTimeout(() => {
        document.getElementById("result").textContent = "";
        if (currentQuestion < quiz.length) {
            loadQuestion();
        } else {
            document.querySelector(".quiz-box").innerHTML =
                "<h2>Quiz terminé !</h2><p>Score : " + score + "/" + quiz.length + "</p>";
        }
    }, 1000);
}

loadQuestion();
</script>

</body>
</html>
