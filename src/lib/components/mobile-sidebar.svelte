<script lang="ts">
import { MenuIcon } from "@lucide/svelte";
import Sidebar from "./sidebar.svelte";
import Sheet from "./ui/sheet/sheet.svelte";
import SheetContent from "./ui/sheet/sheet-content.svelte";
import SheetTrigger from "./ui/sheet/sheet-trigger.svelte";
</script>

<Sheet>
  <SheetTrigger>
    <MenuIcon class="text-white" />
  </SheetTrigger>
  <SheetContent class="p-0 z-100" side="left">
    <Sidebar />
  </SheetContent>
</Sheet>
