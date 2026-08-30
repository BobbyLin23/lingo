<script lang="ts">
import MobileHeader from "$lib/components/mobile-header.svelte";
import Sidebar from "$lib/components/sidebar.svelte";

let { children } = $props();
</script>

<MobileHeader />
<Sidebar class="hidden lg:flex" />
<main class="lg:pl-64 h-screen pt-12.5 lg:pt-0">
  <div class="bg-red-500 h-full">
    {@render children()}
  </div>
</main>
