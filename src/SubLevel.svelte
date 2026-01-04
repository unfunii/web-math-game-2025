<script>
  import './global.css';
  export let onBack;
    let questions = [
      { a: 5, b: 2, answer: 3 },
      { a: 8, b: 3, answer: 5 },
      { a: 4, b: 4, answer: 0 },
      { a: 9, b: 2, answer: 7 }
    ];
  
    let currentIndex = 0;
    let selected = null;
    let dropped = false;
    let isCorrect = null;
  
    // Generate answer options including the correct one + distractors
    function getOptions(answer) {
      let options = new Set([answer]);
      while (options.size < 3) {
        options.add(Math.floor(Math.random() * 10));
      }
      return Array.from(options).sort(() => Math.random() - 0.5);
    }
  
    let options = getOptions(questions[currentIndex].answer);
  
    function handleDrop(event) {
      const dragged = +event.dataTransfer.getData("text/plain");
      selected = dragged;
      dropped = true;
      isCorrect = dragged === questions[currentIndex].answer;
  
      setTimeout(() => {
        if (isCorrect) {
          nextQuestion();
        } else {
          dropped = false;
          selected = null;
        }
      }, 2000);
    }
  
    function nextQuestion() {
      currentIndex++;
      if (currentIndex < questions.length) {
        selected = null;
        dropped = false;
        isCorrect = null;
        options = getOptions(questions[currentIndex].answer);
      }
    }

  </script>
  

  <div class="container">
    <button class="back-button" on:click={onBack}>⬅ Back</button>
  
    {#if currentIndex < questions.length}
      <div class="card">
        <p class="progress">Question {currentIndex + 1} of {questions.length}</p>
  
        {#if dropped}
        <div class="feedback" class:correct={isCorrect} class:wrong={!isCorrect}>
          {isCorrect ? "✅ Correct!" : "❌ Try again!"}
        </div>
      {/if}
        <div class="question">
          {questions[currentIndex].a} − {questions[currentIndex].b} =
          <span
            class="placeholder"
            on:dragover|preventDefault
            on:drop={handleDrop}>
            {#if dropped}
              {selected}
            {:else}
              ?
            {/if}
          </span>
        </div>
  
        <div class="answer-options">
          {#each options as opt}
            <div
              class="answer"
              draggable="true"
              on:dragstart={(e) => e.dataTransfer.setData("text/plain", opt)}>
              {opt}
            </div>
          {/each}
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
    .placeholder {
      width: 80px;
      height: 80px;
      border: 3px dashed #aaa;
      font-size: 40px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      background-color: #fffbe7;
      border-radius: 10px;
      margin-left: 10px;
    }
  
    .answer-options {
      display: flex;
      gap: 20px;
      margin-top: 10px;
    }
  
    .answer {
      background-color: rgba(72, 149, 217, 0.837);
      color: white;
      font-size: 32px;
      padding: 20px 30px;
      border-radius: 15px;
      cursor: grab;
      box-shadow: 0 4px 0 rgba(0, 0, 0, 0.2);
      transition: transform 0.2s ease;
    }
  
    .answer:hover {
      transform: scale(1.05);
      background-color: rgba(89, 126, 212, 0.908);
    }
  
    .feedback {
      font-size: 28px;
      margin-top: 15px;
      font-weight: bold;
    }
</style>
  