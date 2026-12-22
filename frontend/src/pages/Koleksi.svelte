<script>
  import { onMount } from "svelte";
  import { Link } from "svelte-routing";
  import BookCard from "../components/BookCard.svelte";
  import BookModal from "../components/BookModal.svelte";
  import Footer from "../components/Footer.svelte";
  import Navbar from "../components/Navbar.svelte";
  import { booksAPI } from "../lib/api.js";

  const pageSize = 20;
  let bukuTersedia = $state([]);
  let selectedBuku = $state(null);
  let isLoading = $state(false);
  let hasMore = $state(true);
  let errorMessage = $state("");

  onMount(() => loadBooks({ reset: true }));

  async function loadBooks({ reset = false } = {}) {
    if (isLoading) return;

    isLoading = true;
    errorMessage = "";
    try {
      const offset = reset ? 0 : bukuTersedia.length;
      const response = await booksAPI.list(pageSize, offset);
      const page = response.data || [];

      bukuTersedia = reset ? page : [...bukuTersedia, ...page];
      hasMore = page.length === pageSize;
    } catch (error) {
      errorMessage = error.data?.error || error.message || "Gagal memuat koleksi buku.";
    } finally {
      isLoading = false;
    }
  }

  function refreshBooks() {
    bukuTersedia = [];
    hasMore = true;
    loadBooks({ reset: true });
  }
</script>

<main class="min-h-screen bg-page text-navy">
  <div class="mx-auto max-w-7xl px-4 py-4 sm:px-6 sm:py-6">
    <Navbar />
    <header class="mb-8 mt-10 flex flex-wrap items-end justify-between gap-5">
      <div>
        <p class="text-sm font-semibold text-primary">PerpusFun</p>
        <h1 class="text-headline-lg mt-1 text-navy">Koleksi Buku</h1>
        {#if bukuTersedia.length}
          <p class="mt-2 text-body-md text-muted">Menampilkan {bukuTersedia.length} buku dari koleksi.</p>
        {/if}
      </div>
      <Link to="/books/import" class="btn btn-secondary">
        Impor dari OpenLibrary
      </Link>
    </header>

    {#if isLoading && bukuTersedia.length === 0}
      <p class="card py-12 text-center text-body-md text-muted">Memuat koleksi buku...</p>
    {:else if errorMessage && bukuTersedia.length === 0}
      <div role="alert" class="rounded-lg border border-badge-overdue bg-badge-overdue p-5 text-center text-sm text-on-badge-overdue">
        <p>{errorMessage}</p>
        <button onclick={() => loadBooks({ reset: true })} class="mt-3 font-semibold underline">Coba lagi</button>
      </div>
    {:else if bukuTersedia.length}
      <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
        {#each bukuTersedia as buku (buku.id)}
          <BookCard {buku} onbukaDetail={(selected) => (selectedBuku = selected)} />
        {/each}
      </div>
      {#if errorMessage}
        <div role="alert" class="mt-6 rounded-lg border border-badge-overdue bg-badge-overdue p-4 text-center text-sm text-on-badge-overdue">
          <p>{errorMessage}</p>
          <button onclick={() => loadBooks()} class="mt-2 font-semibold underline">Coba lagi</button>
        </div>
      {/if}
      {#if hasMore}
        <div class="mt-8 flex justify-center">
          <button
            onclick={() => loadBooks()}
            disabled={isLoading}
            class="btn btn-primary"
          >
            {isLoading ? "Memuat buku..." : "Muat lebih banyak"}
          </button>
        </div>
      {:else}
        <p class="mt-8 text-center text-body-md text-muted">Semua buku sudah ditampilkan.</p>
      {/if}
    {:else}
      <p class="card p-10 text-center text-body-md text-muted">Belum ada buku di koleksi.</p>
    {/if}
  </div>

  {#if selectedBuku}
    <BookModal buku={selectedBuku} onclose={() => (selectedBuku = null)} onborrowed={refreshBooks} />
  {/if}
  <Footer />
</main>
