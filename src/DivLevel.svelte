<script>
  import './global.css';
  export let onBack;

  let questions = [
    { a: 4, answer: 2 },
    { a: 9, answer: 3 },
    { a: 8, answer: 4 },
    { a: 6, answer: 2 }
  ];

  let currentIndex = 0;
  let selected = 0; // index 0–9 (starts at top)
  let dragging = false;
  let submitted = false;
  let isCorrect = null;

  const center = 130;
  const radius = 100;

  function handleMouseMove(event) {
    if (!dragging) return;

    const rect = event.currentTarget.getBoundingClientRect();
    const x = event.clientX - rect.left - center;
    const y = event.clientY - rect.top - center;

    let angle = Math.atan2(y, x); // in radians
    if (angle < -Math.PI / 2) angle += 2 * Math.PI;

    // Map angle to index: 0 at -90° (top), clockwise
    let index = Math.round(((angle + Math.PI / 2) / (2 * Math.PI)) * 10) % 10;
    selected = index;
  }

  function submit() {
    submitted = true;
    isCorrect = selected === questions[currentIndex].answer;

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
      selected = 0;
      submitted = false;
      isCorrect = null;
    }
  }

</script>

<div class="container">
  <button class="back-button" on:click={onBack}>⬅ Back</button>

  {#if currentIndex < questions.length}
    <div class="card">
      <p >Question {currentIndex + 1} of {questions.length}</p>
      {#if submitted}
        <div class="feedback" class:correct={isCorrect} class:wrong={!isCorrect}>
          {isCorrect ? "✅ Correct!" : "❌ Try Again!"}
        </div>
      {/if}

      <div class="question">
        {questions[currentIndex].a} ÷
        <span style="border-bottom: 2px solid #000; padding: 0 10px;">
          {selected}
        </span>
        = {questions[currentIndex].a / questions[currentIndex].answer}
      </div>

      <div
        class="circle-container"
        on:mousedown={() => dragging = true}
        on:mouseup={() => dragging = false}
        on:mouseleave={() => dragging = false}
        on:mousemove={handleMouseMove}
      >
        {#each Array(10) as _, i}
          <div
            class="number"
            style="
              top: {130 + Math.sin(((i - 2.5) / 10) * 2 * Math.PI) * 100}px;
              left: {130 + Math.cos(((i - 2.5) / 10) * 2 * Math.PI) * 100}px;
            "
          >
            {i}
          </div>
        {/each}

        <div
          class="ball"
          style="
            top: {130 + Math.sin(((selected - 2.5) / 10) * 2 * Math.PI) * 100}px;
            left: {130 + Math.cos(((selected - 2.5) / 10) * 2 * Math.PI) * 100}px;
          "
        >
          +
        </div>
      </div>

      <button class="submit-button" on:click={submit}>Submit</button>

      
    </div>
  {:else}
    <div class="card">
      <h2 class="feedback correct">🎉 Quiz Completed!</h2>
      <p>You can press ⬅ Back to return to level selection.</p>
    </div>
  {/if}
</div>


<style>
  .circle-container {
    position: relative;
    width: 260px;
    height: 260px;
    margin: 0 auto;
    background-color: #fefefe;
    border-radius: 50%;
    border: 2px solid #aaa;
  }

  .number {
    position: absolute;
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background-color: #eee;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: bold;
    font-size: 30px;
    user-select: none;
    transform: translate(-50%, -50%); /* ✅ This fixes the position */
  }


  .ball {
    position: absolute;
    width: 36px;
    height: 36px;
    background-color: rgba(122, 92, 255, 0.4); /* 💜 semi-transparent purple */
    border-radius: 50%;
    color: transparent; /* hide the + sign inside */
    font-weight: bold;
    font-size: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: grab;
    transform: translate(-50%, -50%);
    z-index: 2;
    pointer-events: none; /* optional: lets number receive events */
  }

  .submit-button {
    margin-top: 30px;
  }

  .feedback {
    font-size: 22px;
    margin-top: 20px;
    font-weight: bold;
  }
</style>
