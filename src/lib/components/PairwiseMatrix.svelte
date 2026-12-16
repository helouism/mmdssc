<script lang="ts">
  const scale = [1 / 9, 1 / 8, 1 / 7, 1 / 6, 1 / 5, 1 / 4, 1 / 3, 1 / 2, 1, 2, 3, 4, 5, 6, 7, 8, 9];

  let { title, labels, values, onChange }: {
    title: string;
    labels: string[];
    values: number[][];
    onChange: (row: number, column: number, value: number) => void;
  } = $props();

  function label(value: number): string {
    if (!Number.isFinite(value)) return '—';
    if (Number.isInteger(value)) return String(value);
    return `1/${Math.round(1 / value)}`;
  }
</script>

<section class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
  <h3 class="mb-3 text-sm font-semibold">{title}</h3>
  <div class="overflow-x-auto">
    <table class="w-full border-collapse text-sm">
      <thead><tr>
        <th class="sticky left-0 z-10 bg-white py-2 pr-2 text-left text-xs uppercase tracking-wide text-slate-500">Row</th>
        {#each labels as name (name)}<th class="py-2 pr-2 text-right text-xs uppercase tracking-wide text-slate-500">{name}</th>{/each}
      </tr></thead>
      <tbody>
        {#each labels as rowName, i (rowName)}<tr class="border-t border-slate-100">
          <td class="sticky left-0 z-10 bg-white py-1.5 pr-2 whitespace-nowrap">{rowName}</td>
          {#each labels as _, j (j)}<td class="py-1.5 pr-2 text-right">
            {#if i === j}<span class="font-mono text-xs text-slate-400">1</span>
            {:else if i < j}<select class="rounded border border-slate-200 px-1.5 py-1 text-xs" value={values[i]?.[j] ?? 1} onchange={(event) => onChange(i, j, Number.parseFloat((event.currentTarget as HTMLSelectElement).value))} aria-label={`${rowName} vs column ${j + 1}`}>
              {#each scale as option (option)}<option value={option}>{label(option)}</option>{/each}
            </select>
            {:else}<span class="font-mono text-xs text-slate-500">{label(values[i]?.[j] ?? 1)}</span>{/if}
          </td>{/each}
        </tr>{/each}
      </tbody>
    </table>
  </div>
</section>
