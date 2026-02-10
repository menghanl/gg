<script lang="ts">
    import type { RevHeader } from "./messages/RevHeader";
    import { currentContext } from "./stores.js";

    export let header: RevHeader;

    let context = false;
    $: context = $currentContext?.type == "Revision" && header == $currentContext.header;

    // working copy of another workspace (not this one)
    $: otherWorkspace = !header.is_working_copy && header.workspace_names.length > 0;
</script>

{#if header.is_immutable}
    {#if header.is_working_copy}
        <circle class="wc" class:context cx="9" cy="15" r="6" />
    {:else if otherWorkspace}
        <circle class="other-wc" class:context cx="9" cy="15" r="6" />
    {:else}
        <circle class:context cx="9" cy="15" r="6" />
    {/if}
{:else}
    <circle class:context cx="9" cy="15" r="6" class="mutable" />
    {#if header.is_working_copy}
        <circle class="wc" class:context cx="9" cy="15" r="3" />
    {:else if otherWorkspace}
        <circle class="other-wc" class:context cx="9" cy="15" r="3" />
    {/if}
{/if}

<style>
    circle {
        pointer-events: none;
        stroke: var(--ctp-blue);
        fill: var(--ctp-blue);
    }

    .wc {
        stroke: var(--ctp-green);
        fill: var(--ctp-green);
    }

    .other-wc {
        stroke: var(--ctp-teal);
        fill: var(--ctp-teal);
    }

    .context {
        stroke: var(--ctp-rosewater);
        fill: var(--ctp-rosewater);
    }

    .mutable {
        fill: none;
    }
</style>
