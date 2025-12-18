<script>
    // We need to tell the parent (main page) when this button is clicked
    import { createEventDispatcher } from 'svelte';
    const dispatch = createEventDispatcher();
    
    // We accept a variable "isDarkMode" from the parent
    export let isDarkMode = false;
</script>

<header>
    <button class="theme-toggle" on:click={() => dispatch('toggle')}>
        {isDarkMode ? '☀️' : '🌙'}
    </button>
    <h1>Dad Jokes 🤣</h1>
</header>

<style>
    header {
        position: relative;
        margin-bottom: 20px;
    }
    
    h1 {
        text-transform: uppercase;
        letter-spacing: 2px;
        margin-top: 30px;
        /* We inherit color from the parent's global styles now */
    }

    .theme-toggle {
        position: absolute; 
        top: 0; 
        right: 0;
        background: none; 
        border: none; 
        font-size: 1.5rem; 
        cursor: pointer;
    }
</style>