<script lang="ts">
import "./layout.css";
import { ClerkProvider } from "svelte-clerk";
import favicon from "$lib/assets/favicon.svg";

let { children } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon}>
</svelte:head>
<ClerkProvider> {@render children()} </ClerkProvider>
