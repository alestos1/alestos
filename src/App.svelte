<script lang="ts">
  let milestones = $state([
    { label: 'Registered alestos.com', complete: true },
    { label: 'Created a public repository', complete: true },
    { label: 'Enable GitHub Pages', complete: true },
    { label: 'Connect alestos.com to GitHub Pages', complete: true },
    { label: 'Add site content', complete: false }
  ]);
</script>

<main>
  <ul>
    {#each milestones as milestone (milestone.label)}
      <li>
        <label>
          <input type="checkbox" checked={milestone.complete} disabled />
          {milestone.label}
        </label>
      </li>
    {/each}
  </ul>
</main>

<style>
  :global(body) {
    margin: 0;
    min-block-size: 100dvb;
    display: grid;
    place-content: center;
  }
</style>
