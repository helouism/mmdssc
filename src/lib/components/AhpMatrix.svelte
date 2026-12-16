<script lang="ts">
  import { consistencyFor, principalEigenvector } from '../engines/ahp';
  import { problem, setAhpAlternativeCell, setAhpCell, setAhpMode } from '../store';
  import PairwiseMatrix from './PairwiseMatrix.svelte';

  const criteriaMatrix = $derived($problem.ahpMatrix ?? []);
  const mode = $derived($problem.ahpMode ?? 'hybrid');

  function consistency(index: number) {
    const matrix = $problem.ahpAlternativeMatrices?.[index] ?? [];
    return matrix.length ? consistencyFor(matrix, principalEigenvector(matrix)) : null;
  }
</script>

<section class="space-y-4">
  <div class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
    <div class="flex flex-wrap items-start justify-between gap-3">
      <div><h2 class="text-base font-semibold">AHP pairwise comparisons</h2><p class="text-xs text-slate-500">Saaty 1–9 scale. The reciprocal is written automatically.</p></div>
      <label class="text-xs font-medium text-slate-600">Scoring mode
        <select class="ml-2 rounded border border-slate-300 px-2 py-1 text-xs" value={mode} onchange={(event) => setAhpMode((event.currentTarget as HTMLSelectElement).value as 'hybrid' | 'full')}>
          <option value="hybrid">Hybrid rating</option><option value="full">Full AHP</option>
        </select>
      </label>
    </div>
  </div>

  <PairwiseMatrix title="Criteria weights" labels={$problem.criteria.map((criterion) => criterion.name)} values={criteriaMatrix} onChange={(i, j, value) => setAhpCell(i, j, value)} />

  {#if mode === 'full'}
    <div class="rounded-xl border border-indigo-100 bg-indigo-50/50 p-4 text-xs text-indigo-900">Full AHP derives a local priority vector from each alternative matrix, then combines those vectors with the criteria priorities above.</div>
    {#each $problem.criteria as criterion, criterionIndex (criterion.id)}
      {@const status = consistency(criterionIndex)}
      <div>
        <PairwiseMatrix title={`${criterion.name} — alternative comparisons`} labels={$problem.alternatives} values={$problem.ahpAlternativeMatrices?.[criterionIndex] ?? []} onChange={(i, j, value) => setAhpAlternativeCell(criterionIndex, i, j, value)} />
        {#if status}<p class="mt-1 text-xs {status.consistent ? 'text-emerald-700' : 'text-rose-700'}">Consistency: λmax {status.lambdaMax.toFixed(4)} · CI {status.ci.toFixed(4)} · CR {status.cr.toFixed(4)} — {status.consistent ? 'consistent' : 'inconsistent'} (threshold 0.10)</p>{/if}
      </div>
    {/each}
  {/if}
</section>
