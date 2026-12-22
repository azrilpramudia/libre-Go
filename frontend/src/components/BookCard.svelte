<script>
  let { buku, onbukaDetail } = $props();
</script>

<article class="group flex h-full flex-col overflow-hidden card p-3 transition hover:-translate-y-1 hover:shadow-md">
  <div class="relative aspect-[3/4] overflow-hidden rounded-md bg-soft-blue">
    {#if buku.cover_url}
      <img
        src={buku.cover_url}
        alt={`Sampul ${buku.title}`}
        loading="lazy"
        class="h-full w-full object-cover transition duration-300 group-hover:scale-[1.03]"
      />
    {:else}
      <div class="flex h-full items-center justify-center text-5xl text-primary/40" aria-hidden="true">▤</div>
    {/if}
    <span class="absolute left-3 top-3 rounded-full bg-white/95 px-2.5 py-1 text-xs font-semibold {buku.available > 0 ? 'text-primary' : 'text-muted'}">
      {buku.available > 0 ? `${buku.available} tersedia` : "Habis"}
    </span>
  </div>

  <div class="flex flex-1 flex-col px-2 pb-2 pt-4">
    <h3 class="text-title-md line-clamp-2 min-h-12 text-navy">{buku.title}</h3>
    <p class="mt-1 truncate text-xs text-muted">ISBN: {buku.isbn || "Tidak tersedia"}</p>
    <div class="mt-4 flex items-center justify-between border-t border-border pt-3 tabular-nums">
      <span class="text-xs text-muted">Stok {buku.stock ?? 0}</span>
      <button
        type="button"
        onclick={() => onbukaDetail?.(buku)}
        class="btn btn-secondary btn-sm"
      >
        Lihat detail
      </button>
    </div>
  </div>
</article>
