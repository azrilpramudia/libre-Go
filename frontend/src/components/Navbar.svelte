<script>
  import { Link, navigate } from "svelte-routing";
  import { auth, currentMember, isAuthenticated } from "../lib/auth.js";

  let { searchQuery = $bindable("") } = $props();
  let isMenuOpen = $state(false);
  const path = window.location.pathname;

  function scrollToSection(sectionId) {
    const scroll = () =>
      document.getElementById(sectionId)?.scrollIntoView({
        behavior: "smooth",
        block: "start",
      });

    if (window.location.pathname !== "/") {
      navigate("/");
      window.setTimeout(scroll, 100);
      return;
    }

    scroll();
  }

  function openSection(sectionId) {
    isMenuOpen = false;
    scrollToSection(sectionId);
  }

  function logout() {
    auth.logout();
    navigate("/");
  }
</script>

<nav class="card flex flex-wrap items-center justify-between gap-x-2 gap-y-4 px-4 py-4 sm:gap-x-4 sm:px-6">
  <Link to="/" class="flex shrink-0 items-center gap-3" aria-label="PerpusFun, halaman utama">
    <img src="/logo-perpusfun-icon.png" alt="" class="h-10 w-10 shrink-0" />
    <span class="text-lg font-bold tracking-tight text-navy">Perpus<span class="text-primary">Fun</span></span>
  </Link>

  <div class="hidden items-center gap-6 text-label-lg text-muted sm:flex">
    {@render menu()}
  </div>

  <div class="ml-auto flex items-center gap-3">
    {#if $isAuthenticated}
      <label class="relative hidden md:block">
        <span class="sr-only">Cari buku</span>
        <input
          type="search"
          bind:value={searchQuery}
          placeholder="Cari buku..."
          class="input w-44 py-2 pl-3 pr-9 lg:w-56"
        />
        <span aria-hidden="true" class="absolute right-3 top-1/2 -translate-y-1/2 text-muted">⌕</span>
      </label>
      <Link to="/dashboard" class="hidden text-sm font-medium text-muted transition hover:text-primary sm:block">
        {$currentMember?.full_name?.split(" ")[0] || "Akun"}
      </Link>
      <button
        type="button"
        onclick={logout}
        class="btn btn-secondary hidden sm:inline-flex"
      >
        Keluar
      </button>
    {:else}
      <Link to="/login" class="btn btn-primary">
        Masuk
      </Link>
    {/if}
  </div>

  <button
    type="button"
    class="btn btn-secondary btn-sm sm:hidden"
    aria-expanded={isMenuOpen}
    aria-controls="mobile-menu"
    onclick={() => (isMenuOpen = !isMenuOpen)}
  >
    {isMenuOpen ? "Tutup" : "Menu"}
  </button>

  {#if isMenuOpen}
    <div id="mobile-menu" class="motion-safe:animate-surface-enter flex w-full flex-col items-start gap-4 border-t border-border pt-4 text-label-lg text-muted sm:hidden">
      {@render menu()}
      {#if $isAuthenticated}
        <input type="search" bind:value={searchQuery} aria-label="Cari buku" placeholder="Cari buku..." class="input w-full px-3 py-2" />
        <button type="button" onclick={logout} class="btn btn-secondary w-full">Keluar</button>
      {/if}
    </div>
  {/if}
</nav>

{#snippet navLink(to, label)}
  <Link
    {to}
    aria-current={path === to ? "page" : undefined}
    class="border-b-2 py-1 transition hover:text-primary {path === to ? 'border-primary text-primary' : 'border-transparent'}"
  >
    {label}
  </Link>
{/snippet}

{#snippet menu()}
  {#if $isAuthenticated}
    {@render navLink("/koleksi", "Koleksi Buku")}
    {@render navLink("/dashboard", "Peminjaman")}
  {:else}
    {@render navLink("/", "Beranda")}
    <button type="button" onclick={() => openSection("tentang")} class="border-b-2 border-transparent py-1 transition hover:text-primary">Tentang</button>
    <button type="button" onclick={() => openSection("keunggulan")} class="border-b-2 border-transparent py-1 transition hover:text-primary">Keunggulan</button>
  {/if}
{/snippet}
