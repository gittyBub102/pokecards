<script>
  import { goto } from '$app/navigation';
  let showGate = true;
</script>

{#if showGate}
<div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-rose-900 via-red-900 to-black font-[Poppins]">

  <div class="text-center text-white space-y-6">
    <h1 class="text-4xl md:text-6xl font-extrabold drop-shadow-lg">
      HAPPY BIRTHDAYYYYYYYYY 🎉
    </h1>
<p>Just in case you dont have space for your cards
  or that you're scared it would get damaged  
  by something - I made this website 
  so you can view them whenever you want! 
</p>
 <p> and yes lu bisa buka pake hp #peka, but if you want the best experience use a laptop</p>
 <p> i know its not the best but i hope you like it!</p>
    <button
      on:click={() => goto('/vault')}
      class="bg-white text-indigo-600 px-8 py-4 rounded-full text-xl font-bold shadow-lg hover:scale-105 transition"
    >
      nih ya bang 💖
    </button>
  </div>
</div>
{/if}
