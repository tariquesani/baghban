<script lang="ts">
  import CropMark from './CropMark.svelte';
  import { Badge } from '$lib/components/ui/badge';

  export interface CropDetailRow {
    key: string;
    id: number;
    name: string;
    emoji: string;
    icon: string;
    pills: string[];
    companions: string[];
    conflicts: string[];
    countLabel: string;
    notes: string;
  }

  let { row }: { row: CropDetailRow } = $props();
</script>

<div class="min-w-0 rounded-md border border-border/70 px-2 py-1.5">
  <div class="flex min-w-0 items-center gap-1.5">
    {#if row.icon || row.emoji}
      <CropMark id={row.id} icon={row.icon} emoji={row.emoji} />
    {/if}
    <span class="truncate text-xs font-medium">{row.name}</span>
  </div>
  {#if row.pills.length}
    <div class="mt-1 flex flex-wrap gap-1">
      {#each row.pills as pill (pill)}
        <Badge variant="secondary" class="h-auto px-1.5 py-0 text-[10px] font-normal">{pill}</Badge>
      {/each}
    </div>
  {/if}
  {#if row.companions.length || row.conflicts.length}
    <div class="mt-1 flex flex-wrap gap-1">
      {#each row.companions as name (name)}
        <Badge variant="outline" class="h-auto px-1.5 py-0 text-[10px] font-normal">With {name}</Badge>
      {/each}
      {#each row.conflicts as name (name)}
        <Badge variant="destructive" class="h-auto px-1.5 py-0 text-[10px] font-normal">Avoid {name}</Badge>
      {/each}
    </div>
  {/if}
  {#if row.countLabel || row.notes}
    <p class="mt-1 text-[11px] leading-[1.35] text-muted-foreground">
      {#if row.countLabel}{row.countLabel}{#if row.notes}. {/if}{/if}{row.notes}
    </p>
  {/if}
</div>
