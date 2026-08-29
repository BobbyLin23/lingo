<script lang="ts">
import { LoaderCircleIcon } from "@lucide/svelte";
import {
  ClerkLoaded,
  ClerkLoading,
  Show,
  SignInButton,
  UserButton,
} from "svelte-clerk";
import Mascot from "$lib/assets/mascot.svg";
import Button from "../ui/button/button.svelte";
</script>

<header class="h-20 w-full border-2 border-slate-200 px-4">
  <div
    class="lg:max-w-screen-5xl mx-auto flex items-center justify-between h-full"
  >
    <div class="pt-8 pl-4 pb-7 flex items-center gap-x-3">
      <img src={Mascot} height={40} width={40} alt="Mascot">
      <h1 class="text-2xl font-extrabold text-green-600 tracking-wide">
        Lingo
      </h1>
    </div>
    <ClerkLoading>
      <LoaderCircleIcon class="size-5 text-muted-foreground animate-spin" />
    </ClerkLoading>
    <ClerkLoaded>
      <Show when="signed-in">
        <UserButton afterSignOutUrl="/" />
      </Show>
      <Show when="signed-out">
        <SignInButton
          mode="modal"
          afterSignInUrl="/learn"
          afterSignUpUrl="/learn"
        >
          <Button size="lg" variant="ghost"> Login </Button>
        </SignInButton>
      </Show>
    </ClerkLoaded>
  </div>
</header>
