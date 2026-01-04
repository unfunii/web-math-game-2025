<script>
  import './global.css';
  export let onBack; // callback to go back to level select

  let questions = [
    { a: 3, answer: 4 },
    { a: 2, answer: 6 },
    { a: 5, answer: 2 },
    { a: 7, answer: 1 }
  ];

  let currentIndex = 0;
  let selected = null;
  let submitted = false;
  let isCorrect = null;

  function selectNumber(num) {
    selected = num;
    submitted = false;
  }

  function deleteSelection() {
    selected = null;
    submitted = false;
  }

  function submit() {
    if (selected === questions[currentIndex].answer) {
      isCorrect = true;
      setTimeout(() => {
        next();
      }, 1200);
    } else {
      isCorrect = false;
    }
    submitted = true;
  }

  function next() {
    currentIndex++;
    if (currentIndex < questions.length) {
      selected = null;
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
        {questions[currentIndex].a} ×
        <span class="blank">{selected !== null ? selected : "_"}</span>
        = {questions[currentIndex].a * questions[currentIndex].answer}
      </div>

      <div class="grid">
        {#each Array(9) as _, i}
          <button on:click={() => selectNumber(i + 1)}>{i + 1}</button>
        {/each}
      </div>

      <div class="buttons">
        <button class="submit-button" on:click={submit}>Submit</button>
        <button class="delete-button" on:click={deleteSelection}>Delete</button>
      </div>
    </div>
  {:else}
    <div class="card">
      <h2 class="feedback correct">🎉 Quiz Completed!</h2>
      <p>You can press ⬅ Back to return to level selection.</p>
    </div>
  {/if}
</div>


<style>
  .submit-button, .delete-button {
    padding: 15px 20px;
  }

  .blank {
    display: inline-block;
    width: 50px;
    border-bottom: 3px solid #999;
    margin: 0 5px;
    text-align: center;
    font-size: 40px;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(3, 70px);
    gap: 15px;
    justify-content: center;
    margin-top: 30px;
    margin-bottom: 20px;
  }

  .grid button {
    font-size: 28px;
    padding: 20px;
    border: none;
    border-radius: 15px;
    background-color: rgba(122, 92, 255, 0.882);
    color: white;
    cursor: pointer;
    box-shadow: 0 4px 0 rgba(0, 0, 0, 0.2);
    transition: transform 0.2s ease;
  }

  .grid button:hover {
    transform: scale(1.05);
    background-color: rgb(106, 78, 230);
  }

  .buttons {
    display: flex;
    justify-content: center;
    gap: 20px;
  }



  .feedback {
    font-size: 24px;
    font-weight: bold;
    margin-top: 15px;
  }
</style>