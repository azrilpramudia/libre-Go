<script>
  import { Link } from "svelte-routing";
  import Footer from "../components/Footer.svelte";
  import Navbar from "../components/Navbar.svelte";
  import { booksAPI } from "../lib/api.js";

  let { id } = $props();
  let book = $state(null);
  let isLoading = $state(true);
  let errorMessage = $state("");

  $effect(() => {
    const bookId = id;
    let active = true;

    async function loadBook() {
      isLoading = true;
      errorMessage = "";
      book = null;
      try {
        const data = await booksAPI.getById(bookId);
        if (active) book = data.data || null;
      } catch (error) {
        if (active) {
          errorMessage = error.data?.error || error.message || "Gagal memuat detail buku.";
        }
      } finally {
        if (active) isLoading = false;
      }
    }

    if (bookId) loadBook();
    return () => {
      active = false;
    };
  });

  let readerUrl = $derived(
    book?.openlibrary_id
      ? `https://openlibrary.org${book.openlibrary_id}?embed=true`
      : "",
  );
</script>

<main class="min-h-screen bg-page text-navy">
  <div class="mx-auto max-w-7xl px-4 py-4 sm:px-6 sm:py-6">
    <Navbar />
    <header class="mb-7 mt-10 flex flex-wrap items-end justify-between gap-4">
      <div>
        <p class="text-sm font-semibold text-primary">PerpusFun</p>
        <h1 class="text-headline-lg mt-1 text-navy">Detail buku</h1>
      </div>
      <Link to="/koleksi" class="btn btn-secondary">
        Kembali ke koleksi
      </Link>
    </header>

    {#if isLoading}
      <p class="card p-8 text-center text-body-md text-muted">Memuat detail buku...</p>
    {:else if errorMessage}
      <p role="alert" class="rounded-lg border border-badge-overdue bg-badge-overdue p-6 text-center text-body-md text-on-badge-overdue">{errorMessage}</p>
    {:else if book}
      <section class="flex flex-col gap-7 card p-5 sm:flex-row sm:p-8">
        <div class="h-72 w-full shrink-0 overflow-hidden rounded-md bg-soft-blue sm:w-52">
          {#if book.cover_url}
            <img src={book.cover_url} alt={`Sampul ${book.title}`} class="h-full w-full object-cover" />
          {:else}
            <div class="flex h-full items-center justify-center text-7xl text-primary/40" aria-hidden="true">▤</div>
          {/if}
        </div>
        <div class="flex-1">
          <p class="text-sm font-semibold text-primary">Informasi buku</p>
          <h2 class="text-headline-md mt-2 text-navy">{book.title}</h2>
          <dl class="mt-6 grid gap-4 border-t border-border pt-5 text-sm sm:grid-cols-2 tabular-nums">
            <div><dt class="text-muted">ISBN</dt><dd class="mt-1 font-medium text-navy">{book.isbn || "Tidak tersedia"}</dd></div>
            <div><dt class="text-muted">Total stok</dt><dd class="mt-1 font-medium text-navy">{book.stock}</dd></div>
            <div><dt class="text-muted">Tersedia</dt><dd class="mt-1 font-medium text-navy">{book.available}</dd></div>
          </dl>
        </div>
      </section>

      <section class="mt-10">
        <h2 class="text-headline-md mb-4 text-navy">Baca buku</h2>
        {#if readerUrl}
          <iframe
            title={`Baca ${book.title} di OpenLibrary`}
            src={readerUrl}
            class="h-[75vh] min-h-[480px] w-full card"
            allow="fullscreen"
          ></iframe>
          <p class="mt-3 text-body-md text-muted">
            Pratinjau dan akses baca bergantung pada ketersediaan edisi di OpenLibrary. Jika tidak tampil, kunjungi
            <a href={`https://openlibrary.org${book.openlibrary_id}`} target="_blank" rel="noreferrer" class="font-semibold text-primary underline">
              OpenLibrary
            </a>.
          </p>
        {:else}
          <p class="card p-6 text-body-md text-muted">
            Pratinjau baca OpenLibrary tidak tersedia untuk buku ini.
          </p>
        {/if}
      </section>
    {/if}
  </div>
  <Footer />
</main>
