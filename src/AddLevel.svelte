<script>
  export let onBack;

  let count = 0;
  let currentIndex = 0;
  let submitted = false;
  let isCorrect = null;

  let questions = [
    { a: 2, b: 2, answer: 4 },
    { a: 3, b: 4, answer: 7 },
    { a: 1, b: 5, answer: 6 },
    { a: 8, b: 3, answer: 11 }
  ];

  function add() {
    count++;
  }

  function deleteCount() {
    if (count > 0) count--;
  }

  function submit() {
    submitted = true;
    isCorrect = count === questions[currentIndex].answer;

    setTimeout(() => {
      if (isCorrect) {
        next();
      } else {
        submitted = false;
        isCorrect = null;
      }
    }, 1500); 
  }


  function next() {
    currentIndex++;
    if (currentIndex < questions.length) {
      count = 0;
      submitted = false;
      isCorrect = null;
    }
  }
</script>

<div class="container">
  <button class="back-button" on:click={onBack}>⬅ Back</button>

  {#if currentIndex < questions.length}
    <div class="card">
      <p class="progress">Question {currentIndex + 1} of {questions.length}</p>

      {#if submitted}
        <div class="feedback" class:correct={isCorrect} class:wrong={!isCorrect}>
          {isCorrect ? "✅ Correct!" : "❌ Try Again!"}
        </div>
      {/if}

      <div class="question">
        {questions[currentIndex].a} + {questions[currentIndex].b} =
        <span class="blank">{count}</span>
      </div>

      <div class="button-row">
        <button class="minus-button" on:click={deleteCount}>−</button>
        <button class="plus-button" on:click={add}>＋</button>
      </div>

      <button class="submit-button" on:click={submit}>SUBMIT</button>
    </div>
  {:else}
    <div class="card">
      <h2 class="feedback correct">🎉 Quiz Completed!</h2>
      <p>You can press ⬅ Back to return to level selection.</p>
    </div>
  {/if}
</div>


<style>
.question-box {
  background-color: #fff;
  padding: 40px;
  border-radius: 30px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 25px;
}

.status {
  font-size: 28px;
  font-weight: bold;
  margin: 10px 0;
}


.answer {
  font-weight: bold;
  text-decoration: underline;
}


.button-row {
  display: flex;
  gap: 20px; /* Closer spacing */
  justify-content: center;
}

.plus-button, .minus-button {
  font-size: 45px;
  border: none;
  border-radius: 25px;
  font-weight: bold;
  color: white;
  cursor: pointer;
  box-shadow: 0 6px 0 rgba(0, 0, 0, 0.2);
  transition: transform 0.2s ease, background-color 0.3s ease, box-shadow 0.3s ease;
}

.plus-button:hover, .minus-button:hover {
  transform: scale(1.05);
}

.plus-button {
  background-color: #56b2e8;
  padding: 15px 40px;
}

.plus-button:hover {
  background-color: #3d9bd2;
}

.minus-button {
  background-color: #ef5b5b;
  padding: 25px 50px;
}

.minus-button:hover {
  background-color: #d34242;
}

</style>
