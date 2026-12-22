<script>
  import { Link, navigate } from "svelte-routing";
  import { auth, authIsLoading, authError } from "../lib/auth.js";

  let isLogin = $state(true);
  let nama = $state("");
  let email = $state("");
  let phone = $state("");
  let password = $state("");
  let localError = $state("");

  async function handleSubmit(e) {
    e.preventDefault();
    localError = "";

    try {
      if (isLogin) {
        await auth.login(email, password);
        navigate("/dashboard");
      } else {
        await auth.register(nama, email, phone, password);
        await auth.login(email, password);
        navigate("/dashboard");
      }
    } catch (err) {
      localError = err.data?.error || err.message || "Terjadi kesalahan.";
    }
  }

  function clearError() {
    localError = "";
    auth.clearError();
  }
</script>

<main class="flex min-h-screen items-center justify-center bg-page px-5 py-10 text-navy">
  <section class="w-full max-w-md card p-7 sm:p-9">
    <Link to="/" class="inline-flex items-center gap-3" aria-label="Kembali ke halaman utama">
      <img src="/logo-perpusfun-icon.png" alt="" class="h-10 w-10 shrink-0" />
      <span class="text-lg font-bold tracking-tight">Perpus<span class="text-primary">Fun</span></span>
    </Link>

    <div class="mt-9">
      <p class="text-sm font-semibold text-primary">{isLogin ? "Selamat datang kembali" : "Mulai membaca bersama kami"}</p>
      <h1 class="text-headline-lg mt-2 text-navy">{isLogin ? "Masuk ke akun" : "Buat akun baru"}</h1>
      <p class="mt-2 text-body-md text-muted">
        {isLogin ? "Masuk untuk mengelola buku dan peminjamanmu." : "Daftar untuk mulai menjelajahi koleksi buku."}
      </p>
    </div>

    <form onsubmit={handleSubmit} class="mt-7 space-y-4">
      {#if localError || $authError}
        <div role="alert" class="rounded-md border border-badge-overdue bg-badge-overdue px-4 py-3 text-sm text-on-badge-overdue">
          {localError || $authError}
          <button type="button" onclick={clearError} class="ml-2 font-semibold underline">Tutup</button>
        </div>
      {/if}

      {#if !isLogin}
        <div>
          <label for="inputNama" class="mb-1.5 block text-sm font-medium text-navy">Nama lengkap</label>
          <input
            id="inputNama"
            type="text"
            bind:value={nama}
            required
            autocomplete="name"
            placeholder="Nama kamu"
            class="input w-full px-4 py-3"
          />
        </div>
        <div>
          <label for="inputPhone" class="mb-1.5 block text-sm font-medium text-navy">Nomor telepon <span class="font-normal text-muted">(opsional)</span></label>
          <input
            id="inputPhone"
            type="tel"
            bind:value={phone}
            autocomplete="tel"
            placeholder="08xxxxxxxxxx"
            class="input w-full px-4 py-3"
          />
        </div>
      {/if}

      <div>
        <label for="inputEmail" class="mb-1.5 block text-sm font-medium text-navy">Email</label>
        <input
          id="inputEmail"
          type="email"
          bind:value={email}
          required
          autocomplete="email"
          placeholder="nama@email.com"
          class="input w-full px-4 py-3"
        />
      </div>

      <div>
        <label for="inputPassword" class="mb-1.5 block text-sm font-medium text-navy">Password</label>
        <input
          id="inputPassword"
          type="password"
          bind:value={password}
          required
          autocomplete={isLogin ? "current-password" : "new-password"}
          minlength={isLogin ? undefined : 6}
          placeholder="Masukkan password"
          class="input w-full px-4 py-3"
        />
      </div>

      <button
        type="submit"
        disabled={$authIsLoading}
        class="btn btn-primary mt-2 w-full"
      >
        {$authIsLoading ? "Memproses..." : isLogin ? "Masuk" : "Daftar"}
      </button>
    </form>

    <p class="mt-6 text-center text-body-md text-muted">
      {isLogin ? "Belum punya akun?" : "Sudah punya akun?"}
      <button
        type="button"
        onclick={() => (isLogin = !isLogin)}
        class="ml-1 font-semibold text-primary hover:text-navy"
      >
        {isLogin ? "Daftar" : "Masuk"}
      </button>
    </p>
    <Link to="/" class="mt-5 block text-center text-sm font-medium text-muted transition hover:text-primary">Kembali ke beranda</Link>
  </section>
</main>
