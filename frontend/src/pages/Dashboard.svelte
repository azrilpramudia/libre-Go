<script>
  import { Link, navigate } from "svelte-routing";
  import { currentMember, isAuthenticated } from "../lib/auth.js";
  import { loansAPI } from "../lib/api.js";
  import Footer from "../components/Footer.svelte";
  import Navbar from "../components/Navbar.svelte";

  let loans = $state([]);
  let isLoadingLoans = $state(false);
  let loansError = $state("");

  // Redirect to login if not authenticated
  $effect(() => {
    if (!$isAuthenticated) {
      navigate("/login");
    }
  });

  // Fetch loans when component mounts
  $effect(() => {
    if ($currentMember?.id) {
      fetchLoans();
    }
  });

  async function fetchLoans() {
    if (!$currentMember?.id) return;

    isLoadingLoans = true;
    loansError = "";

    try {
      const response = await loansAPI.listByMember($currentMember.id);
      if (response.success) {
        loans = response.data || [];
      } else {
        loansError = response.error || "Failed to load loans";
      }
    } catch (err) {
      loansError = err.data?.error || err.message || "Error loading loans";
    } finally {
      isLoadingLoans = false;
    }
  }

  function getStatusBadge(loan) {
    const status = loan.status?.toLowerCase();
    if (status === "returned") {
      return { label: "Dikembalikan", class: "badge-returned" };
    }
    if (status === "overdue" || new Date(loan.due_at) < new Date()) {
      return { label: "Terlambat", class: "badge-overdue" };
    }
    return { label: "Dipinjam", class: "badge-borrowed" };
  }

  function formatDate(dateString) {
    if (!dateString) return "-";
    const date = new Date(dateString);
    return date.toLocaleDateString("id-ID", {
      year: "numeric",
      month: "short",
      day: "numeric",
    });
  }
</script>

<main class="min-h-screen bg-page text-navy">
  <div class="mx-auto max-w-7xl px-4 py-4 sm:px-6 sm:py-6">
    <Navbar />
    <section class="mt-10 card p-7 sm:p-9">
      <div class="flex flex-col gap-6 sm:flex-row sm:items-center sm:justify-between">
        <div>
          <p class="text-sm font-semibold text-primary">Ringkasan akun</p>
          <h1 class="text-headline-lg mt-2 text-navy">
            Halo, {$currentMember?.full_name || "Member"}
          </h1>
          <p class="mt-2 text-body-md text-muted">{$currentMember?.email}</p>
          {#if $currentMember?.phone}
            <p class="mt-1 text-body-md text-muted">{$currentMember.phone}</p>
          {/if}
        </div>
        <div class="min-w-40 rounded-lg bg-soft-blue p-5">
          <p class="text-sm font-medium text-primary">Total peminjaman</p>
          <p class="mt-2 text-3xl font-bold tabular-nums text-navy">{loans.length}</p>
        </div>
      </div>
    </section>

    <section class="mt-10">
      <div class="mb-5 flex flex-wrap items-end justify-between gap-4">
        <div>
          <p class="text-sm font-semibold text-primary">Aktivitas akun</p>
          <h2 class="text-headline-md mt-1 text-navy">Riwayat peminjaman</h2>
        </div>
        <button
          type="button"
          onclick={fetchLoans}
          disabled={isLoadingLoans}
          class="btn btn-secondary"
        >
          {isLoadingLoans ? "Memuat..." : "Perbarui"}
        </button>
      </div>

        <!-- Loading State -->
        {#if isLoadingLoans}
          <div class="card p-12 text-center">
            <div class="mx-auto h-9 w-9 animate-spin rounded-full border-4 border-badge-borrowed border-t-primary"></div>
            <p class="mt-4 text-body-md text-muted">Memuat data peminjaman...</p>
          </div>
        {/if}

        <!-- Error State -->
        {#if loansError && !isLoadingLoans}
          <div role="alert" class="rounded-lg border border-badge-overdue bg-badge-overdue px-5 py-4 text-sm text-on-badge-overdue">
            {loansError}
            <button
              type="button"
              onclick={() => (loansError = "")}
              class="ml-2 font-semibold underline"
            >
              Tutup
            </button>
          </div>
        {/if}

        <!-- Loans Table -->
        {#if !isLoadingLoans && loans.length > 0}
          <ul class="space-y-3 md:hidden">
            {#each loans as loan (loan.id)}
              {@const badge = getStatusBadge(loan)}
              <li class="card p-4">
                <div class="flex items-center justify-between gap-3">
                  <span class="font-mono text-xs text-muted">Buku {loan.book_id.slice(0, 8)}...</span>
                  <span class="badge {badge.class}">{badge.label}</span>
                </div>
                <dl class="mt-3 grid grid-cols-2 gap-3 text-body-md tabular-nums">
                  <div><dt class="text-muted">Tanggal pinjam</dt><dd>{formatDate(loan.borrowed_at)}</dd></div>
                  <div><dt class="text-muted">Jatuh tempo</dt><dd>{formatDate(loan.due_at)}</dd></div>
                  <div><dt class="text-muted">Dikembalikan</dt><dd>{formatDate(loan.returned_at)}</dd></div>
                  <div><dt class="text-muted">Denda</dt><dd>Rp {loan.fine_amount?.toLocaleString("id-ID") || "0"}</dd></div>
                </dl>
              </li>
            {/each}
          </ul>
          <div class="card hidden overflow-x-auto md:block">
            <table class="w-full min-w-245 text-left tabular-nums">
              <thead class="bg-page">
                <tr class="border-b border-border">
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">ID peminjaman</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">ID buku</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">Tanggal pinjam</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">Jatuh tempo</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">Dikembalikan</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">Status</th>
                  <th class="px-5 py-4 text-xs font-semibold uppercase tracking-wide text-muted">Denda</th>
                </tr>
              </thead>
              <tbody>
                {#each loans as loan (loan.id)}
                  {@const badge = getStatusBadge(loan)}
                  <tr class="border-b border-border last:border-0 hover:bg-page">
                    <td class="px-5 py-4 font-mono text-xs text-muted">{loan.id.slice(0, 8)}...</td>
                    <td class="px-5 py-4 font-mono text-xs text-muted">{loan.book_id.slice(0, 8)}...</td>
                    <td class="px-5 py-4 text-sm text-muted">{formatDate(loan.borrowed_at)}</td>
                    <td class="px-5 py-4 text-sm text-muted">{formatDate(loan.due_at)}</td>
                    <td class="px-5 py-4 text-sm text-muted">{formatDate(loan.returned_at)}</td>
                    <td class="px-5 py-4">
                      <span class="badge {badge.class}">{badge.label}</span>
                    </td>
                    <td class="px-5 py-4 text-sm font-semibold text-navy">
                      Rp {loan.fine_amount?.toLocaleString("id-ID") || "0"}
                    </td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {/if}

        <!-- Empty State -->
        {#if !isLoadingLoans && loans.length === 0 && !loansError}
          <div class="card p-10 text-center">
            <h3 class="text-title-md text-navy">Belum ada peminjaman</h3>
            <p class="mt-2 text-body-md text-muted">Mulai jelajahi koleksi buku untuk menemukan bacaanmu.</p>
            <Link to="/koleksi" class="btn btn-primary mt-5">
              Jelajahi koleksi
            </Link>
          </div>
        {/if}
      </section>
  </div>
  <Footer />
</main>
