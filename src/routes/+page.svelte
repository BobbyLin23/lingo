<script lang="ts">
import Button from "$lib/components/ui/button/button.svelte";
</script>

<div class="flex flex-col justify-center items-center min-h-screen gap-2">
  <Button> Default </Button>
  <Button variant="primary"> Primary </Button>
  <Button variant="primaryOutline"> PrimaryOutline </Button>
  <Button variant="secondary"> Secondary </Button>
  <Button variant="secondaryOutline"> SecondaryOutline </Button>
  <Button variant="danger"> Danger </Button>
  <Button variant="dangerOutline">DangerOutline</Button>
  <Button variant="super"> Super </Button>
  <Button variant="superOutline">SuperOutline</Button>
  <Button variant="ghost">Ghost</Button>
  <Button variant="sidebar">Sidebar</Button>
  <Button variant="sidebarOutline">SidebarOutline</Button>
</div>
