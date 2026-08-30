<script lang="ts">
import { LoaderCircleIcon } from "@lucide/svelte";
import {
  ClerkLoaded,
  ClerkLoading,
  Show,
  SignInButton,
  SignUpButton,
} from "svelte-clerk";
import Hero from "$lib/assets/hero.svg";
import Button from "$lib/components/ui/button/button.svelte";
</script>

<div
  class="max-w-247 mx-auto flex-1 w-full flex flex-col lg:flex-row items-center justify-center p-4 gap-2"
>
  <div class="relative size-60 lg:size-106 mb-8 lg:mb-0">
    <img src={Hero} alt="Hero">
  </div>
  <div class="flex flex-col items-center gap-y-8">
    <h1
      class="text-xl lg:text-3xl font-bold text-neutral-600 max-w-120 text-center"
    >
      Learn, practice, and master new languages with Lingo.
    </h1>
    <div class="flex flex-col items-center gap-y-3 max-w-82.5 w-full">
      <ClerkLoading>
        <LoaderCircleIcon class="size-5 text-muted-foreground animate-spin" />
      </ClerkLoading>
      <ClerkLoaded>
        <Show when="signed-out">
          <SignUpButton
            mode="modal"
            afterSignInUrl="/learn"
            afterSignUpUrl="/learn"
          >
            <Button size="lg" variant="secondary" class="w-full">
              Get Started
            </Button>
          </SignUpButton>
          <SignInButton
            mode="modal"
            afterSignInUrl="/learn"
            afterSignUpUrl="/learn"
          >
            <Button size="lg" variant="primaryOutline" class="w-full">
              I already have an account
            </Button>
          </SignInButton>
        </Show>
        <Show when="signed-in">
          <Button size="lg" variant="secondary" class="w-full" href="/learn">
            Continue Learning
          </Button>
        </Show>
      </ClerkLoaded>
    </div>
  </div>
</div>
