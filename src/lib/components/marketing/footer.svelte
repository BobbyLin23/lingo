<script lang="ts">
import Es from "$lib/assets/es.svg";
import Fr from "$lib/assets/fr.svg";
import Hr from "$lib/assets/hr.svg";
import It from "$lib/assets/it.svg";
import Jp from "$lib/assets/jp.svg";
import Button from "../ui/button/button.svelte";
</script>

<footer class="hidden lg:block h-20 w-full border-t-2 border-slate-200 p-2">
  <div class="max-w-5xl mx-auto flex items-center justify-evenly h-full">
    <Button size="lg" variant="ghost">
      <img
        src={Hr}
        alt="Croatian"
        height={32}
        width={40}
        class="mr-4 rounded-md"
      >
      Croatian
    </Button>
    <Button size="lg" variant="ghost">
      <img
        src={Es}
        alt="Spanish"
        height={32}
        width={40}
        class="mr-4 rounded-md"
      >
      Spanish
    </Button>
    <Button size="lg" variant="ghost">
      <img src={Fr} alt="French" height={32} width={40} class="mr-4 rounded-md">
      French
    </Button>
    <Button size="lg" variant="ghost">
      <img
        src={It}
        alt="Italian"
        height={32}
        width={40}
        class="mr-4 rounded-md"
      >
      Italian
    </Button>
    <Button size="lg" variant="ghost">
      <img
        src={Jp}
        alt="Japanese"
        height={32}
        width={40}
        class="mr-4 rounded-md"
      >
      Japanese
    </Button>
  </div>
</footer>
