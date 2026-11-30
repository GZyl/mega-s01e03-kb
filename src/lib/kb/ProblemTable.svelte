<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { causeOf, uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  // One row per problem found in a merged ticket, each linked to the issue filed for it.
  type Problem = { key: string; label: string; issue: string };
  let { ticket, problems }: { ticket: number; problems: Problem[] } = $props();

  // Counted as the kb counts: by cause (tenant and channel). A report the desk read as a one-day move
  // stays counted where it is filed, and also makes up its own problem, 'one-day'.
  const inProblem = (r: Report, key: string): boolean =>
    key === 'one-day' ? notes.oneDayMove.includes(r.id) : (causeOf(r, tenantOf(r)) ?? 'unplaced') === key;

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === ticket));
  const rows = $derived(
    problems.map((p) => {
      const rs = merged.filter((r) => inProblem(r, p.key));
      const days = rs.map((r) => r.receivedAt.slice(0, 10)).sort();
      return { ...p, count: rs.length, tenants: new Set(rs.map((r) => r.tenant)).size, first: days[0], last: days[days.length - 1] };
    }),
  );
  const placed = $derived(merged.filter((r) => problems.some((p) => p.key !== 'one-day' && inProblem(r, p.key))).length);
  const oneDay = $derived(merged.filter((r) => notes.oneDayMove.includes(r.id)));
</script>

<p class="sum">
  <strong>{merged.length}</strong> unique reports merged into #{ticket} ·
  <strong>{rows.length}</strong> problems
</p>

<table>
  <thead>
    <tr><th>problem</th><th>reports</th><th>tenants</th><th>seen</th><th>issue</th></tr>
  </thead>
  <tbody>
    {#each rows as r (r.key)}
      <tr>
        <td>{r.label}</td>
        <td>{r.count}</td>
        <td>{r.tenants}</td>
        <td>{r.first} → {r.last}</td>
        <td><a href={r.issue}>#{r.issue.split('/').pop()}</a></td>
      </tr>
    {/each}
  </tbody>
</table>

{#if oneDay.length}
  <p class="note">{oneDay.length} one-day reports are also counted under the cause they are filed by tenant.</p>
{/if}

{#if placed !== merged.length}
  <p class="warn">{merged.length - placed} reports fit none of these problems. Read them before you trust this table.</p>
{/if}

<style>
  .sum { font-size: 1.1rem; }
  .warn { color: var(--warn); font-weight: 600; }
  .note { color: var(--muted); font-size: 0.85em; }
</style>
