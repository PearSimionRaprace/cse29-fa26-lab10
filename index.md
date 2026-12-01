# Where is this?
![Where is this?](./R9136421.jpg)
<a href="food.md">Food </a>

> [Homework](https://cse29.site/#assignments)

<div> 
  <p>Guess where this is</p>
  <input type="text" id="user-answer" placeholder="Type your answer">
  <button onclick="checkAnswer()">Check</button>

  <p id="result"></p>
</div>

<script>
  function checkAnswer(){
    const input = document.getElementById("user-answer").value.trim().toLowerCase();
    const resultText = document.getElementById("result");

    const correctAnswer = "zhuhai";
    if (input === correctAnswer) {
      resultText.textContent = "Right!";
      resultText.style.color = "green";
    } else {
      resultText.textContent = "Wrong!";
      resultText.style.color = "red";
    }
  }
</script>
