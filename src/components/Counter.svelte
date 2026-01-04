<script>
	let count = 0;
  
	function increment() {
	  count++;
	}
  </script>
  
  <h1>Counter: {count}</h1>
  <button on:click={increment}>Click Me</button>