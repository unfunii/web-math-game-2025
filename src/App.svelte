<script>
	import AddLevel from "./AddLevel.svelte";
  import SubLevel from "./SubLevel.svelte";
  import MultiLevel from "./MultiLevel.svelte";
  import DivLevel from "./DivLevel.svelte";
  import './global.css';

	let stage="start"; //"start" = Start page, "levels" = Show levels

	function startGame() {
		stage = "levels"; 
	}

	function addLevel() {
		stage = "addLevel";
	}

  function subLevel() {
    stage = "subLevel";
  }

  function multiLevel() {
    stage = "multiLevel";
  }

  function divLevel() {
    stage = "divLevel";
  }

  function handleLevelComplete() {
    stage = "completed"; 
  }
</script>

{#if stage === "start"}
  <div class="container">
    <button class="start-button" on:click={startGame}>START</button>
  </div>
{/if}

{#if stage === "levels"}
  <div class="container">
    <h2>Select Level</h2>
    <div class="level-grid">
      <button class="level-button add" on:click={addLevel}>+</button>
      <button class="level-button sub" on:click={subLevel}>−</button>
      <button class="level-button mul" on:click={multiLevel}>×</button>
      <button class="level-button div" on:click={divLevel}>÷</button>
    </div>
  </div>
{/if}


{#if stage === "addLevel"}
  <AddLevel onComplete={handleLevelComplete} onBack={() => stage = "levels"} />

{/if}

{#if stage === "subLevel"}
  <SubLevel onBack={() => stage = "levels"} />
{/if}

{#if stage === "multiLevel"}
  <MultiLevel onBack={() => stage = "levels"} />
{/if}

{#if stage === "divLevel"}
  <DivLevel onBack={() => stage = "levels"} />
{/if}

<style>
  .start-button {
    padding: 25px 60px;
    font-size: 36px;
    background-color: #6b66c3;
    color: white;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    font-family: "Comic Sans MS", cursive;
    font-weight: bold;
    box-shadow: 0 6px #ccc;
    transition: transform 0.2s ease;
  }

  .start-button:hover {
    transform: scale(1.05);
    background-color: rgba(47, 20, 87, 0.747)
  }

  .level-grid {
    display: grid;
    grid-template-columns: repeat(2, 150px);
    grid-gap: 20px;
    justify-content: center;
    margin-top: 30px;
  }

  .level-button {
    color: white;
    padding: 25px 60px;
    font-size: 60px;
    border: none;
    border-radius: 25px;
    font-weight: bold;
    box-shadow: 0 6px 0 rgba(0, 0, 0, 0.2);
    cursor: pointer;
    transition: transform 0.2s ease, background-color 0.3s ease, box-shadow 0.3s ease;
  }

  .level-button.add {
    background-color: rgb(90, 201, 90);
  }

  .level-button.sub {
    background-color: rgb(203, 47, 47);
  }

  .level-button.mul {
    background-color: rgb(44, 44, 205);
  }

  .level-button.div {
    background-color: rgb(111, 3, 111);
  }

  .level-button.add:hover {
    background-color: rgb(0, 120, 0); 
    transform: scale(1.05);
  }

  .level-button.sub:hover {
    background-color: rgb(160, 30, 30); 
    transform: scale(1.05);
  }

  .level-button.mul:hover {
    background-color: rgb(30, 30, 160); 
    transform: scale(1.05);
  }

  .level-button.div:hover {
    background-color: rgb(85, 0, 85); 
    transform: scale(1.05);
  }
</style>