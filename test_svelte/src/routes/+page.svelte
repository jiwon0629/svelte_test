<script>
	let count = $state(0);
</script>

<nav>
	<a href="/about">About 페이지로 이동</a>
</nav>

<h1>홈 페이지</h1>
<button onclick={() => count++}>클릭: {count}</button>