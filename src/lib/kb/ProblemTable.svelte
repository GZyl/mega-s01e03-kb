<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { causeOf, uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  // One row per problem found in a merged ticket, each linked to the issue filed for it.
  type Problem = { key: string; label: string; issue: string };
  let { ticket, problems }: { ticket: number; problems: Problem[] } = $props();

  // A report the desk read as a one-day move is its own problem: a day/month swap cannot move a date by one day.
  const problemOf = (r: Report): string =>
    notes.oneDayMove.includes(r.id) ? 'one-day' : (causeOf(r, tenantOf(r)) ?? 'unplaced');

  const merged = $derived(uniqueById(reports as Report[]).filter((r) => r.mergedInto === ticket));
  const rows = $derived(
    problems.map((p) => {
      const rs = merged.filter((r) => problemOf(r) === p.key);
      const days = rs.map((r) => r.receivedAt.slice(0, 10)).sort();
      return { ...p, count: rs.length, tenants: new Set(rs.map((r) => r.tenant)).size, first: days[0], last: days[days.length - 1] };
    }),
  );
  const placed = $derived(rows.reduce((n, r) => n + r.count, 0));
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

{#if placed !== merged.length}
  <p class="warn">{merged.length - placed} reports fit none of these problems. Read them before you trust this table.</p>
{/if}

<style>
  .sum { font-size: 1.1rem; }
  .warn { color: var(--warn); font-weight: 600; }
</style>
