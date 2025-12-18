<script>
	import { fly, fade, slide } from 'svelte/transition';
	import { onMount } from 'svelte';
	
	// NEW: Import the Header component we just made
	import Header from '$lib/Header.svelte';

	let joke = 'Click the button to get a joke!';
	let isLoading = false;
	let isCopied = false;
	let isDarkMode = false;
	let searchTerm = '';
	let favorites = [];

	onMount(() => {
		const saved = localStorage.getItem('dadJokesFavorites');
		if (saved) {
			favorites = JSON.parse(saved);
		}
	});

	$: if (typeof localStorage !== 'undefined') {
		localStorage.setItem('dadJokesFavorites', JSON.stringify(favorites));
	}

	async function fetchJoke() {
		isLoading = true;
		isCopied = false;
		
		try {
			let url = 'https://icanhazdadjoke.com/';
			if (searchTerm.trim() !== '') {
				url = `https://icanhazdadjoke.com/search?term=${searchTerm}`;
			}

			const response = await fetch(url, { headers: { Accept: 'application/json' } });
			const data = await response.json();

			if (searchTerm.trim() !== '') {
				if (data.results && data.results.length > 0) {
					const randomIndex = Math.floor(Math.random() * data.results.length);
					joke = data.results[randomIndex].joke;
				} else {
					joke = `No jokes found about "${searchTerm}".`;
				}
			} else {
				joke = data.joke;
			}
		} catch (error) {
			joke = "Oops! Something went wrong.";
		}
		
		isLoading = false;
	}

	function copyToClipboard() {
		navigator.clipboard.writeText(joke);
		isCopied = true;
		setTimeout(() => isCopied = false, 2000);
	}
	
	function toggleTheme() {
		isDarkMode = !isDarkMode;
	}

	function toggleFavorite() {
		if (favorites.includes(joke)) {
			favorites = favorites.filter(j => j !== joke);
		} else {
			favorites = [joke, ...favorites];
		}
	}
	
	function removeFavorite(item) {
		favorites = favorites.filter(j => j !== item);
	}
</script>

<div class="app-container" class:dark={isDarkMode}>
	<main>
		<Header {isDarkMode} on:toggle={toggleTheme} />

		<div class="search-box">
			<input 
				type="text" 
				placeholder="Search (e.g. cat, work)..." 
				bind:value={searchTerm} 
				on:keydown={(e) => e.key === 'Enter' && fetchJoke()}
			/>
		</div>
		
		<div class="joke-card">
			<div class="joke-content">
				{#if isLoading}
					<p class="joke loading" in:fade>Fetching...</p>
				{:else}
					{#key joke}
						<p class="joke" in:fly={{ y: 20, duration: 500 }}>{joke}</p>
					{/key}
				{/if}
			</div>

			<button class="heart-btn" on:click={toggleFavorite} title="Save to Favorites">
				{favorites.includes(joke) ? '❤️' : '🤍'}
			</button>
		</div>
		
		<div class="buttons">
			<button class="primary" on:click={fetchJoke} disabled={isLoading}>
				{searchTerm ? 'Search Jokes' : 'Get Random Joke'}
			</button>

			<button class="secondary" on:click={copyToClipboard} disabled={isLoading}>
				{isCopied ? 'Copied! ✅' : 'Copy 📋'}
			</button>
		</div>

		{#if favorites.length > 0}
			<div class="favorites-section" transition:slide>
				<h3>My Favorites ({favorites.length})</h3>
				<ul>
					{#each favorites as fav}
						<li transition:slide|local>
							<span>{fav}</span>
							<button on:click={() => removeFavorite(fav)}>❌</button>
						</li>
					{/each}
				</ul>
			</div>
		{/if}
	</main>
</div>

<style>
	/* --- GLOBAL VARIABLES --- */
	.app-container {
		--bg-color: #f4f4f4;
		--card-bg: white;
		--text-color: #333;
		--secondary-text: #555;
		--input-bg: #fff;
		--border-color: #ddd;
		
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		background-color: var(--bg-color);
		font-family: 'Segoe UI', sans-serif;
		transition: background-color 0.3s ease;
		padding: 20px;
	}

	.app-container.dark {
		--bg-color: #222;
		--card-bg: #333;
		--text-color: #fff;
		--secondary-text: #ddd;
		--input-bg: #444;
		--border-color: #555;
	}

	main {
		width: 100%;
		max-width: 500px;
		background-color: var(--card-bg);
		border-radius: 15px;
		box-shadow: 0 10px 25px rgba(0,0,0,0.1);
		padding: 2rem;
		text-align: center;
		position: relative;
	}

	/* Note: The h1 and toggle styles were moved to Header.svelte */

	.search-box input {
		width: 100%;
		padding: 12px;
		border-radius: 8px;
		border: 1px solid var(--border-color);
		background: var(--input-bg);
		color: var(--text-color);
		font-size: 1rem;
		margin-bottom: 20px;
		box-sizing: border-box;
	}

	.joke-card {
		background: rgba(0,0,0,0.03);
		border-radius: 10px;
		padding: 20px;
		margin-bottom: 20px;
		position: relative;
		min-height: 100px;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.joke {
		font-size: 1.3rem;
		color: var(--secondary-text);
		margin: 0;
		line-height: 1.5;
	}

	.heart-btn {
		position: absolute;
		top: 5px;
		right: 5px;
		background: none;
		border: none;
		font-size: 1.5rem;
		cursor: pointer;
		padding: 0;
		transition: transform 0.2s;
	}
	.heart-btn:hover { transform: scale(1.2); }

	.buttons { display: flex; gap: 10px; margin-bottom: 30px; }
	
	button {
		padding: 12px 20px;
		border: none;
		border-radius: 8px;
		font-weight: bold;
		cursor: pointer;
		font-size: 1rem;
		transition: transform 0.1s;
	}
	button:active { transform: scale(0.98); }

	.primary { background: #ff3e00; color: white; flex: 2; }
	.secondary { background: #e0e0e0; color: #333; flex: 1; }
	.dark .secondary { background: #555; color: white; }

	.favorites-section {
		text-align: left;
		border-top: 1px solid var(--border-color);
		padding-top: 20px;
	}
	
	.favorites-section h3 {
		color: var(--text-color);
		font-size: 1.1rem;
		margin-bottom: 10px;
	}

	ul { list-style: none; padding: 0; margin: 0; }
	
	li {
		background: rgba(0,0,0,0.03);
		margin-bottom: 8px;
		padding: 10px;
		border-radius: 6px;
		display: flex;
		justify-content: space-between;
		align-items: center;
		color: var(--secondary-text);
		font-size: 0.9rem;
	}

	li button {
		background: none;
		padding: 5px;
		font-size: 0.8rem;
		margin-left: 10px;
	}
</style>