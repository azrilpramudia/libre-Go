<script>
  import { Link, navigate } from "svelte-routing";
  import { currentMember, isAuthenticated } from "../lib/auth.js";
  import { loansAPI } from "../lib/api.js";

  import { fade } from "svelte/transition";

  let { buku, onclose, onborrowed } = $props();

  let isBorrowing = $state(false);
  let borrowError = $state("");
  let borrowSuccess = $state(false);
  let available = $state(0);

  $effect(() => {
    available = buku.available;
  });

  function tutupModal() {
    onclose?.();
  }

  async function pinjamBuku() {
    borrowError = "";
    borrowSuccess = false;

    if (!$isAuthenticated || !$currentMember?.id) {
      tutupModal();
      navigate("/login");
      return;
    }

    isBorrowing = true;
    try {
      await loansAPI.borrow(buku.id, $currentMember.id);
      borrowSuccess = true;
      available -= 1;
      onborrowed?.();
    } catch (error) {
      borrowError = error.data?.error || error.message || "Gagal meminjam buku.";
    } finally {
      isBorrowing = false;
    }
  }
</script>

<div out:fade={{ duration: 150 }} class="fixed inset-0 z-50 flex items-center justify-center overflow-y-auto p-4">
  <button
    type="button"
    aria-label="Tutup detail buku"
    class="absolute inset-0 bg-slate-950/45 backdrop-blur-sm"
    onclick={tutupModal}
  ></button>

  <div
    role="dialog"
    aria-modal="true"
    aria-labelledby="book-modal-title"
    tabindex="-1"
    class="motion-safe:animate-surface-enter relative z-10 my-auto w-full max-w-xl card p-6 shadow-2xl sm:p-8"
  >
    <button
      type="button"
      aria-label="Tutup"
      class="absolute right-5 top-5 flex h-9 w-9 items-center justify-center rounded-full bg-surface-subtle text-muted transition hover:bg-border hover:text-navy"
      onclick={tutupModal}
    >
      ✕
    </button>

    <div class="flex flex-col gap-5 pr-8 sm:flex-row">
      <div class="h-40 w-32 shrink-0 overflow-hidden rounded-md bg-soft-blue">
        {#if buku.cover_url}
          <img src={buku.cover_url} alt={`Sampul ${buku.title}`} class="h-full w-full object-cover" />
        {:else}
          <div class="flex h-full items-center justify-center text-5xl text-primary/40" aria-hidden="true">▤</div>
        {/if}
      </div>
      <div class="pt-1">
        <p class="text-xs font-semibold uppercase tracking-wider text-primary">Informasi buku</p>
        <h2 id="book-modal-title" class="text-headline-md mt-2 text-navy">{buku.title}</h2>
        <p class="mt-2 text-body-md text-muted">ISBN: {buku.isbn || "Tidak tersedia"}</p>
        <span class="mt-4 inline-flex rounded-full px-3 py-1 text-xs font-semibold {available > 0 ? 'bg-soft-blue text-primary' : 'bg-surface-subtle text-muted'}">
          {available > 0 ? `${available} salinan tersedia` : "Stok habis"}
        </span>
      </div>
    </div>

    <dl class="mt-6 grid grid-cols-2 gap-3 tabular-nums rounded-lg bg-page p-4 text-sm">
      <div>
        <dt class="text-muted">Total stok</dt>
        <dd class="mt-1 font-semibold text-navy">{buku.stock}</dd>
      </div>
      <div>
        <dt class="text-muted">Tersedia</dt>
        <dd class="mt-1 font-semibold text-navy">{available}</dd>
      </div>
    </dl>

    {#if borrowError}
      <p role="alert" class="mt-4 rounded-md bg-badge-overdue px-4 py-3 text-body-md text-on-badge-overdue">{borrowError}</p>
    {/if}
    {#if borrowSuccess}
      <p role="status" class="mt-4 rounded-md bg-soft-blue px-4 py-3 text-body-md text-primary">Buku berhasil dipinjam.</p>
    {/if}

    <div class="mt-7 flex flex-wrap justify-end gap-3">
      <button
        type="button"
        onclick={tutupModal}
        class="btn btn-secondary"
      >
        Tutup
      </button>
      <Link
        to={`/books/${buku.id}`}
        onclick={tutupModal}
        class="btn btn-secondary"
      >
        Detail buku
      </Link>
      <button
        type="button"
        onclick={pinjamBuku}
        disabled={available < 1 || isBorrowing || borrowSuccess}
        class="btn btn-primary"
      >
        {isBorrowing ? "Memproses..." : borrowSuccess ? "Berhasil dipinjam" : available < 1 ? "Stok habis" : "Pinjam Buku"}
      </button>
    </div>
  </div>
</div>
