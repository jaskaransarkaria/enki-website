<script lang="ts">
  import { loadStripe } from "@stripe/stripe-js/pure.js";
  import { onMount } from "svelte";
  import { basket } from "#lib/stores/basket.js";
  import { createCheckoutSession } from "./createCheckoutSession";
  import { PUBLIC_STRIPE_KEY } from "$app/env/public";
  import { CLIENT_API_BASE } from "#lib/utils/setServerUrl.js";

  let stripePromise: any = $state(); // eslint-disable-line @typescript-eslint/no-explicit-any
  interface Props {
    loading?: boolean;
  }

  let { loading = $bindable(false) }: Props = $props();

  onMount(async () => {
    // Create an instance of the Stripe object with your publishable API key
    // importing from pure means that stripe is not loaded before it's required.
    // however it will continue to track users once it has been loaded to the page
    // https://mtlynch.io/stripe-recording-its-customers/
    stripePromise = await loadStripe(PUBLIC_STRIPE_KEY as string);
  });

  // eslint-disable-next-line @typescript-eslint/no-explicit-any
  const handleClick = async (stripePromise: any, basket: any) => {
    loading = true;
    await createCheckoutSession(stripePromise, basket, CLIENT_API_BASE);
  };
</script>

<button
  id="checkout-button"
  class="goto-checkout"
  onclick={async () => await handleClick(stripePromise, $basket)}
>
  Checkout
</button>

<style>
  .goto-checkout {
    border: none;
    background-color: white;
    border-radius: 4px;
    transition: filter 0.25s;
    border: 2px solid #ff6600;
    color: #ff6600;
  }

  button:hover {
    color: #ff8c00;
    border: 2px solid #ff8c00;
    cursor: pointer;
  }
</style>
