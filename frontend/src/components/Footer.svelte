<script>
  import { Link } from "svelte-routing";
</script>

<footer class="mt-20 border-t border-border bg-white">
  <div class="mx-auto flex max-w-7xl flex-col gap-6 px-6 py-8 sm:flex-row sm:items-center sm:justify-between">
    <Link to="/" class="flex items-center gap-3">
      <img src="/logo-perpusfun-icon.png" alt="" class="h-9 w-9 shrink-0" />
      <span class="font-bold text-navy">Perpus<span class="text-primary">Fun</span></span>
    </Link>
    <p class="text-body-md text-muted">Temukan bacaan berikutnya, kapan saja.</p>
    <nav aria-label="Navigasi footer" class="flex gap-5 text-sm font-medium text-muted">
      <Link to="/koleksi" class="transition hover:text-primary">Koleksi</Link>
      <Link to="/login" class="transition hover:text-primary">Akun</Link>
    </nav>
  </div>
</footer>
