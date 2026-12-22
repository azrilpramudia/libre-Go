<script>
  import { Link } from "svelte-routing";
  import BookCard from "../components/BookCard.svelte";
  import BookModal from "../components/BookModal.svelte";
  import Footer from "../components/Footer.svelte";
  import Navbar from "../components/Navbar.svelte";
  import { booksAPI } from "../lib/api.js";
  import { currentMember, isAuthenticated } from "../lib/auth.js";

  let bukuPopuler = $state([]);
  let searchQuery = $state("");
  let isLoadingBooks = $state(false);
  let booksError = $state("");
  let isAuth = $derived($isAuthenticated);
  let filteredBuku = $derived(
    bukuPopuler.filter((buku) =>
      buku.title?.toLowerCase().includes(searchQuery.toLowerCase())
    )
  );
  let showModal = $state(false);
  let selectedBuku = $state(null);

  $effect(() => {
    if (isAuth) {
      loadBooks();
    } else {
      bukuPopuler = [];
      searchQuery = "";
      booksError = "";
      isLoadingBooks = false;
    }
  });

  async function loadBooks() {
    isLoadingBooks = true;
    booksError = "";
    try {
      const response = await booksAPI.list(8);
      bukuPopuler = response.data || [];
    } catch (error) {
      booksError = error.data?.error || error.message || "Gagal memuat koleksi buku.";
    } finally {
      isLoadingBooks = false;
    }
  }

  function handleBukaDetail(buku) {
    selectedBuku = buku;
    showModal = true;
  }
</script>

<main class="min-h-screen overflow-hidden bg-page text-navy">
  <div class="mx-auto w-full max-w-7xl px-4 py-4 sm:px-6 sm:py-6">
    <Navbar bind:searchQuery />

    {#if isAuth}
      <section class="mt-10 rounded-xl border border-badge-borrowed bg-white p-7 shadow-sm sm:p-10">
        <p class="text-sm font-semibold text-primary">Perpustakaan digital</p>
        <div class="mt-2 flex flex-col gap-5 sm:flex-row sm:items-end sm:justify-between">
          <div>
            <h1 class="text-headline-lg text-navy">
              Halo, {$currentMember?.full_name || "Member"}
            </h1>
            <p class="mt-2 text-muted">Temukan bacaan baru dari koleksi perpustakaan.</p>
          </div>
          <Link to="/koleksi" class="btn btn-primary w-fit">
            Jelajahi semua buku <span aria-hidden="true">→</span>
          </Link>
        </div>
      </section>

      <section class="py-12">
        <div class="mb-6 flex flex-wrap items-end justify-between gap-4">
          <div>
            <p class="text-sm font-semibold text-primary">Pilihan untukmu</p>
            <h2 class="text-headline-md mt-1 text-navy">Koleksi Buku</h2>
          </div>
          <Link to="/koleksi" class="text-sm font-semibold text-primary transition hover:text-navy">Lihat semua</Link>
        </div>

        <div class="grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-4">
          {#if isLoadingBooks}
            <p class="col-span-full card p-8 text-center text-body-md text-muted">Memuat koleksi buku...</p>
          {:else if booksError}
            <div role="alert" class="col-span-full rounded-lg border border-badge-overdue bg-badge-overdue p-5 text-sm text-on-badge-overdue">{booksError}</div>
          {:else if filteredBuku.length > 0}
            {#each filteredBuku as buku (buku.id)}
              <BookCard {buku} onbukaDetail={handleBukaDetail} />
            {/each}
          {:else}
            <div class="col-span-full card px-6 py-14 text-center">
              <h3 class="text-title-md text-navy">{searchQuery.trim() ? "Buku tidak ditemukan" : "Koleksi belum tersedia"}</h3>
              <p class="mt-2 text-body-md text-muted">{searchQuery.trim() ? "Coba kata pencarian lain." : "Silakan kembali lagi nanti."}</p>
            </div>
          {/if}
        </div>
      </section>
    {:else}
      <section class="grid items-center gap-10 py-8 md:grid-cols-2 md:py-12">
        <div class="max-w-xl">
          <span class="inline-flex rounded-full border border-badge-borrowed bg-soft-blue px-3 py-1.5 text-xs font-semibold text-primary">
            Ruang baru untuk membaca
          </span>
          <h1 class="text-headline-lg sm:text-display-lg mt-6 text-navy">
            Temukan cerita <span class="text-primary">berikutnya.</span>
          </h1>
          <p class="text-body-lg mt-5 max-w-lg text-muted">
            Jelajahi koleksi buku, lihat ketersediaan, dan kelola peminjaman dengan mudah dalam satu perpustakaan digital.
          </p>
          <div class="mt-8 flex flex-wrap gap-3">
            <Link to="/koleksi" class="btn btn-primary">
              Jelajahi koleksi <span aria-hidden="true">→</span>
            </Link>
            <Link to="/daftar" class="btn btn-secondary">
              Buat akun
            </Link>
          </div>
          <div class="mt-10 flex gap-8 border-t border-border pt-6">
            <div>
              <p class="text-xl font-bold text-navy">24/7</p>
              <p class="mt-1 text-xs text-muted">Akses koleksi</p>
            </div>
            <div class="h-10 w-px bg-border"></div>
            <div>
              <p class="text-xl font-bold text-navy">Mudah</p>
              <p class="mt-1 text-xs text-muted">Kelola peminjaman</p>
            </div>
          </div>
        </div>

        <div class="relative mx-auto w-full max-w-lg">
          <div class="absolute -inset-4 rounded-[2rem] bg-badge-borrowed/70"></div>
          <div class="relative overflow-hidden rounded-xl bg-primary p-7 text-white sm:p-10">
            <div class="flex items-start justify-between">
              <div>
                <p class="text-sm font-medium text-badge-borrowed">PerpusFun</p>
                <p class="mt-2 text-2xl font-bold leading-snug sm:text-3xl">Banyak ide bermula dari satu halaman.</p>
              </div>
              <span class="ml-4 flex h-12 w-12 shrink-0 items-center justify-center rounded-lg bg-white/15 text-2xl" aria-hidden="true">▤</span>
            </div>
            <div class="mt-10 grid grid-cols-3 gap-3" aria-hidden="true">
              <div class="h-32 rounded-md bg-white/15"></div>
              <div class="mt-5 h-32 rounded-md bg-white/25"></div>
              <div class="h-32 rounded-md bg-white/10"></div>
            </div>
            <div class="mt-6 flex items-center justify-between border-t border-white/20 pt-5 text-sm text-badge-borrowed">
              <span>Koleksi yang terus bertambah</span>
              <span aria-hidden="true">✦</span>
            </div>
          </div>
        </div>
      </section>

      <section id="tentang" class="scroll-mt-8 border-y border-border py-12">
        <div class="max-w-3xl">
          <p class="text-sm font-semibold text-primary">Tentang PerpusFun</p>
          <h2 class="text-headline-md mt-2 text-navy">Membaca jadi lebih mudah diakses.</h2>
          <p class="mt-4 leading-7 text-muted">
            PerpusFun membantu pembaca menemukan buku, memeriksa ketersediaan, dan mengelola peminjaman tanpa proses yang rumit.
          </p>
        </div>
      </section>

      <section id="keunggulan" class="scroll-mt-8 py-12">
        <div class="mb-7 max-w-2xl">
          <p class="text-sm font-semibold text-primary">Dirancang untuk pembaca</p>
          <h2 class="text-headline-md mt-2 text-navy">Semua yang dibutuhkan, tanpa kerumitan.</h2>
        </div>
        <div class="grid gap-4 md:grid-cols-3">
          <article class="card p-6">
            <span class="flex h-10 w-10 items-center justify-center rounded-md bg-soft-blue font-semibold text-primary" aria-hidden="true">01</span>
            <h3 class="text-title-md mt-5 text-navy">Cari dengan mudah</h3>
            <p class="mt-2 text-body-md text-muted">Temukan judul buku dan informasi ketersediaan dalam satu tempat.</p>
          </article>
          <article class="card p-6">
            <span class="flex h-10 w-10 items-center justify-center rounded-md bg-soft-blue font-semibold text-primary" aria-hidden="true">02</span>
            <h3 class="text-title-md mt-5 text-navy">Kelola peminjaman</h3>
            <p class="mt-2 text-body-md text-muted">Pantau buku yang dipinjam dan tanggal pengembaliannya.</p>
          </article>
          <article class="card p-6">
            <span class="flex h-10 w-10 items-center justify-center rounded-md bg-soft-blue font-semibold text-primary" aria-hidden="true">03</span>
            <h3 class="text-title-md mt-5 text-navy">Akses kapan saja</h3>
            <p class="mt-2 text-body-md text-muted">Jelajahi koleksi buku dari perangkat yang kamu gunakan.</p>
          </article>
        </div>
      </section>
    {/if}
  </div>

  {#if showModal}
    <BookModal buku={selectedBuku} onclose={() => (showModal = false)} onborrowed={loadBooks} />
  {/if}

  <Footer />
</main>
