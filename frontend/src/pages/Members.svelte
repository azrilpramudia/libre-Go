<script>
  import { onMount } from "svelte";
  import Footer from "../components/Footer.svelte";
  import Navbar from "../components/Navbar.svelte";
  import { membersAPI } from "../lib/api.js";

  const pageSize = 20;
  let members = $state([]);
  let offset = $state(0);
  let hasNextPage = $state(false);
  let isLoading = $state(true);
  let errorMessage = $state("");

  onMount(loadMembers);

  async function loadMembers(nextOffset = offset) {
    isLoading = true;
    errorMessage = "";
    try {
      const response = await membersAPI.list(pageSize, nextOffset);
      members = response.data || [];
      offset = nextOffset;
      hasNextPage = members.length === pageSize;
    } catch (error) {
      errorMessage = error.data?.error || error.message || "Gagal memuat daftar member.";
    } finally {
      isLoading = false;
    }
  }
</script>

<main class="min-h-screen bg-page text-navy">
  <div class="mx-auto max-w-7xl px-4 py-4 sm:px-6 sm:py-6">
    <Navbar />
    <header class="mb-7 mt-10">
      <div>
        <p class="text-sm font-semibold text-primary">PerpusFun</p>
        <h1 class="text-headline-lg mt-1 text-navy">Daftar member</h1>
        <p class="mt-2 text-body-md text-muted">Anggota terdaftar di PerpusFun.</p>
      </div>
    </header>

    {#if isLoading}
      <p class="card p-8 text-center text-body-md text-muted">Memuat daftar member...</p>
    {:else if errorMessage}
      <div role="alert" class="rounded-lg border border-badge-overdue bg-badge-overdue p-6 text-center text-sm text-on-badge-overdue">
        <p>{errorMessage}</p>
        <button onclick={() => loadMembers()} class="mt-3 font-semibold underline">Coba lagi</button>
      </div>
    {:else if members.length}
      <div class="overflow-x-auto card">
        <table class="w-full min-w-[520px] text-left">
          <thead class="border-b border-border bg-page text-xs uppercase tracking-wide text-muted">
            <tr>
              <th class="px-6 py-4 font-semibold">Nama member</th>
              <th class="px-6 py-4 font-semibold">Tanggal bergabung</th>
            </tr>
          </thead>
          <tbody>
            {#each members as member (member.id)}
              <tr class="border-b border-border last:border-0 hover:bg-page">
                <td class="px-6 py-4 text-sm font-medium text-navy">{member.full_name}</td>
                <td class="px-6 py-4 text-sm tabular-nums text-muted">
                  {member.created_at
                    ? new Date(member.created_at).toLocaleDateString("id-ID", {
                        year: "numeric",
                        month: "short",
                        day: "numeric",
                      })
                    : "-"}
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>

      <nav aria-label="Navigasi daftar member" class="mt-6 flex items-center justify-between">
        <button
          onclick={() => loadMembers(Math.max(0, offset - pageSize))}
          disabled={offset === 0 || isLoading}
          class="btn btn-secondary"
        >
          Sebelumnya
        </button>
        <span class="text-sm text-muted">Halaman {Math.floor(offset / pageSize) + 1}</span>
        <button
          onclick={() => loadMembers(offset + pageSize)}
          disabled={!hasNextPage || isLoading}
          class="btn btn-primary"
        >
          Berikutnya
        </button>
      </nav>
    {:else}
      <p class="card p-8 text-center text-body-md text-muted">Belum ada member terdaftar.</p>
    {/if}
  </div>
  <Footer />
</main>
