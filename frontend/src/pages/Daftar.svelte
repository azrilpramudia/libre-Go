<script>
  import { Link, navigate } from "svelte-routing";
  import { auth, authIsLoading } from "../lib/auth.js";

  let showPassword = $state(false);
  let nama = $state("");
  let email = $state("");
  let phone = $state("");
  let password = $state("");
  let errorMessage = $state("");

  async function handleFormSubmit(event) {
    event.preventDefault();
    errorMessage = "";
    try {
      await auth.register(nama, email, phone, password);
      await auth.login(email, password);
      navigate("/dashboard");
    } catch (error) {
      errorMessage = error.data?.error || error.message || "Pendaftaran gagal.";
    }
  }
</script>

<main class="flex min-h-screen items-center justify-center bg-page px-5 py-10 text-navy">
  <section class="w-full max-w-lg card p-7 sm:p-9">
    <Link to="/" class="inline-flex items-center gap-3" aria-label="Kembali ke halaman utama">
      <img src="/logo-perpusfun-icon.png" alt="" class="h-10 w-10 shrink-0" />
      <span class="text-lg font-bold tracking-tight">Perpus<span class="text-primary">Fun</span></span>
    </Link>

    <div class="mt-8">
      <p class="text-sm font-semibold text-primary">Selamat datang</p>
      <h1 class="text-headline-lg mt-2">Buat akun baru</h1>
      <p class="mt-2 text-body-md text-muted">Isi data berikut untuk bergabung dengan PerpusFun.</p>
    </div>

    <form class="mt-7 space-y-4" onsubmit={handleFormSubmit}>
      {#if errorMessage}
        <div role="alert" class="rounded-md border border-badge-overdue bg-badge-overdue px-4 py-3 text-sm text-on-badge-overdue">{errorMessage}</div>
      {/if}

      <div>
        <label for="nama" class="mb-1.5 block text-sm font-medium text-navy">Nama lengkap</label>
        <input
          type="text"
          id="nama"
          bind:value={nama}
          required
          autocomplete="name"
          placeholder="Nama kamu"
          class="input w-full px-4 py-3"
        />
      </div>

      <div>
        <label for="email" class="mb-1.5 block text-sm font-medium text-navy">Email</label>
        <input
          type="email"
          id="email"
          bind:value={email}
          required
          autocomplete="email"
          placeholder="nama@email.com"
          class="input w-full px-4 py-3"
        />
      </div>

      <div>
        <label for="phone" class="mb-1.5 block text-sm font-medium text-navy">Nomor telepon <span class="font-normal text-muted">(opsional)</span></label>
        <input
          type="tel"
          id="phone"
          bind:value={phone}
          autocomplete="tel"
          placeholder="08xxxxxxxxxx"
          class="input w-full px-4 py-3"
        />
      </div>

      <div>
        <label for="password" class="mb-1.5 block text-sm font-medium text-navy">Password</label>
        <div class="relative">
          <input
            type={showPassword ? "text" : "password"}
            id="password"
            bind:value={password}
            required
            minlength="6"
            autocomplete="new-password"
            placeholder="Minimal 6 karakter"
            class="input w-full px-4 py-3 pr-20"
          />
          <button
            type="button"
            onclick={() => (showPassword = !showPassword)}
            class="absolute right-3 top-1/2 -translate-y-1/2 rounded-lg px-2 py-1 text-xs font-semibold text-primary hover:bg-soft-blue"
          >
            {showPassword ? "Sembunyikan" : "Lihat"}
          </button>
        </div>
      </div>

      <button
        type="submit"
        disabled={$authIsLoading}
        class="btn btn-primary w-full"
      >
        {$authIsLoading ? "Mendaftarkan..." : "Daftar"}
      </button>
    </form>

    <p class="mt-6 text-center text-body-md text-muted">
      Sudah punya akun?
      <Link to="/login" class="ml-1 font-semibold text-primary hover:text-navy">Masuk</Link>
    </p>
    <Link to="/" class="mt-4 block text-center text-sm font-medium text-muted transition hover:text-primary">Kembali ke beranda</Link>
  </section>
</main>
