<script lang="ts">
import { cn } from "$lib/utils";

type Props = {
  class?: string;
};

let { class: className }: Props = $props();
</script>

<div
  class={cn(
      "flex bg-blue-500 h-full lg:w-[256px] lg:fixed left-0 top-0 px-4 border-r-2 flex-col",
      className,
    )}
>
  Sidebar
</div>
