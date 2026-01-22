<script lang="ts">
  type Card = {
    id: number;
    name: string;
    img: string;
  };

  const cards: Card[] = [
    { id: 1, name: "Celine Card 1", img: "/cards/card1.png" },
    { id: 2, name: "Celine Card 2", img: "/cards/card2.png" },
    { id: 3, name: "Celine Card 3", img: "/cards/card3.png" },
    { id: 4, name: "Celine Card 4", img: "/cards/card4.png" }
  ];

  let active: Card | null = null;
  let rx = 0;
  let ry = 0;

  const isTouch =
    typeof window !== "undefined" &&
    window.matchMedia("(hover: none)").matches;

  function tilt(e: MouseEvent): void {
    if (isTouch) return;

    const el = e.currentTarget as HTMLElement;
    const r = el.getBoundingClientRect();

    const x = (e.clientX - r.left) / r.width;
    const y = (e.clientY - r.top) / r.height;

    rx = (y - 0.5) * -18;
    ry = (x - 0.5) * 18;

    el.style.setProperty("--mx", `${x * 100}%`);
    el.style.setProperty("--my", `${y * 100}%`);
  }

  function dragTilt(e: TouchEvent): void {
    const el = e.currentTarget as HTMLElement;
    const r = el.getBoundingClientRect();
    const t = e.touches[0];

    const x = (t.clientX - r.left) / r.width;
    const y = (t.clientY - r.top) / r.height;

    rx = (y - 0.5) * -14;
    ry = (x - 0.5) * 14;

    el.style.setProperty("--mx", `${x * 100}%`);
    el.style.setProperty("--my", `${y * 100}%`);
  }

  function reset(): void {
    rx = 0;
    ry = 0;
  }
</script>

<!-- CARD GRID -->
<div class="vault">
  {#each cards as card}
    <button class="card" on:click={() => (active = card)}>
      <img src={card.img} alt={card.name} />
    </button>
  {/each}
</div>

<!-- VIEWER -->
{#if active}
  <div class="overlay">
    <div
      class="viewer"
      role="button"
      tabindex="0"
      on:mousemove={tilt}
      on:mouseleave={reset}
      style="transform: rotateX({rx}deg) rotateY({ry}deg);"
    >
      <img src={active.img} alt={active.name} />
      <div class="holo"></div>
    </div>

   <button
  class="back back-fixed"
  type="button"
  on:click={() => (active = null)}
>
  Back
</button>

  </div>
{/if}

<style>
  .vault {
    display: flex;
    gap: 2rem;
    justify-content: center;
    align-items: center;
    min-height: 100svh;
    background: radial-gradient(circle at top, #330000, #000);
  }

  @media (max-width: 640px) {
    .vault {
      flex-direction: column;
      padding: 2rem 0;
    }
  }

  .card {
    background: none;
    border: none;
    width: 170px;
    cursor: pointer;
  }

  .card img {
    width: 100%;
    border-radius: 16px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.6);
  }

  .overlay {
    position: fixed;
    inset: 0;
    background: radial-gradient(circle, #140000, #000);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 1.5rem;
    z-index: 50;
  }

  .viewer {
    position: relative;
    width: 320px;
    aspect-ratio: 2 / 3;
    border-radius: 20px;
    transform-style: preserve-3d;
    transition: transform 0.12s ease;
  }

  .viewer img {
    width: 100%;
    height: 100%;
    border-radius: 20px;
    box-shadow: 0 40px 120px rgba(0, 0, 0, 0.9);
  }

  .holo {
    position: absolute;
    inset: 0;
    border-radius: 20px;
    pointer-events: none;
    background:
      linear-gradient(
        120deg,
        rgba(255,255,255,0.08),
        rgba(255,255,255,0.35),
        rgba(255,255,255,0.08)
      ),
      radial-gradient(
        circle at var(--mx, 50%) var(--my, 50%),
        rgba(255,255,255,0.45),
        transparent 45%
      );
    mix-blend-mode: color-dodge;
    opacity: 0.3;
  }

  .back {
  padding: 14px 38px;
  border-radius: 999px;
  font-weight: 900;
  font-size: 1rem;

  background: white;
  color: #330000;

  border: none;
  cursor: pointer;

  box-shadow:
    0 8px 25px rgba(255,255,255,0.35),
    0 0 0 2px rgba(255,255,255,0.15);

  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.back:hover {
  transform: translateY(-2px);
  box-shadow:
    0 12px 35px rgba(255,255,255,0.5),
    0 0 0 2px rgba(255,255,255,0.25);
}

</style>
