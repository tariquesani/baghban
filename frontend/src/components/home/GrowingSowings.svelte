<script lang="ts">
  import ChevronDownIcon from '@lucide/svelte/icons/chevron-down';
  import * as Collapsible from '$lib/components/ui/collapsible';

  type SowingLine = { id: string; label: string };

  let { sowings }: { sowings: SowingLine[] } = $props();

  const later = $derived(sowings.slice(1));
</script>

{#if sowings.length === 1}
  <p>{sowings[0].label}</p>
{:else if later.length}
  <Collapsible.Root>
    <Collapsible.Trigger class="growing-sowing">
      <span>{sowings[0].label}</span>
      <ChevronDownIcon aria-hidden="true" />
    </Collapsible.Trigger>
    <Collapsible.Content>
      <div class="later">
        {#each later as sowing (sowing.id)}
          <p>{sowing.label}</p>
        {/each}
      </div>
    </Collapsible.Content>
  </Collapsible.Root>
{/if}

<style>
  p {
    margin: 0;
    color: #191d17;
    font-size: 0.9rem;
  }

  :global(button.growing-sowing) {
    display: inline;
    margin: 0;
    padding: 0;
    border: 0;
    background: transparent;
    color: #191d17;
    font: inherit;
    font-size: 0.9rem;
    line-height: 1.35;
    text-align: left;
    cursor: pointer;
  }

  :global(button.growing-sowing:focus-visible) {
    outline: 2px solid #191d17;
    outline-offset: 2px;
  }

  :global(button.growing-sowing svg) {
    display: inline-block;
    width: 0.9rem;
    height: 0.9rem;
    margin-left: 4px;
    vertical-align: -0.15em;
    transition: transform 150ms ease;
  }

  :global(button.growing-sowing[data-state='open'] svg) {
    transform: rotate(180deg);
  }

  .later {
    display: flex;
    flex-direction: column;
    gap: 2px;
    margin-top: 2px;
  }

  .later p {
    color: #5c6560;
  }
</style>
