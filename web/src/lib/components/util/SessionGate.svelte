<script lang="ts">
	import { page } from '$app/state';
	import { useSession, useSignIn } from '#lib/api/queries.js';
	import { Button } from '#lib/components/ui/button/index.js';
	import * as Empty from '#lib/components/ui/empty/index.js';
	import * as Field from '#lib/components/ui/field/index.js';
	import { Input } from '#lib/components/ui/input/index.js';
	import * as Kbd from '#lib/components/ui/kbd/index.js';
	import { Spinner } from '#lib/components/ui/spinner/index.js';
	import type { Snippet } from 'svelte';
	import Seal from './Seal.svelte';

	let { children }: { children: Snippet } = $props();

	const session = useSession();
	const signIn = useSignIn();

	let password = $state('');
	// Keeps the gate up a moment after a sign in, so the seal comes down first.
	let stamping = $state(false);
	let leaving = $state(false);
	const sealed = $derived((stamping && signIn.isSuccess) || leaving);
	const signInUrl = $derived(
		`/api/session/oidc?next=${encodeURIComponent(page.url.pathname + page.url.search + page.url.hash)}`
	);

	function submit(event: SubmitEvent) {
		event.preventDefault();
		stamping = true;
		signIn.mutate(password, {
			onSuccess: () => {
				password = '';
				setTimeout(() => (stamping = false), 500);
			},
			onError: () => (stamping = false)
		});
	}
</script>

<!-- The back button can restore the page from the cache with the seal down. -->
<svelte:window onpageshow={() => (leaving = false)} />

{#if session.data && (!session.data.signed_in || stamping)}
	<Empty.Root class="min-h-dvh">
		<Empty.Header>
			<Empty.Media>
				{#if sealed}
					<Seal publicKey="inkan" class="size-14 animate-stamp" />
				{:else}
					<Seal state="blank" class="size-14" />
				{/if}
			</Empty.Media>
			<Empty.Title>Sign in</Empty.Title>
			<Empty.Description>
				{session.data.mode === 'oidc'
					? 'Use your account to open the ledger.'
					: 'Enter the password to open the ledger.'}
			</Empty.Description>
		</Empty.Header>
		<Empty.Content>
			{#if session.data.mode === 'oidc'}
				<!-- A page load, the browser goes to the provider and comes back. -->
				<Button
					href={signInUrl}
					size="lg"
					data-sveltekit-reload
					autofocus
					onclick={() => (leaving = true)}
				>
					Continue to {session.data.oidc_host}
				</Button>
				<p class="text-xs text-muted-foreground">or press <Kbd.Root>Enter</Kbd.Root></p>
			{:else}
				<form onsubmit={submit} class="w-full">
					<!-- Password managers file a login under its username. -->
					<input type="text" autocomplete="username" value="inkan" hidden readonly />
					<Field.Group>
						<Field.Field data-invalid={signIn.isError ? true : undefined}>
							<Field.Label for="password">Password</Field.Label>
							<Input
								id="password"
								type="password"
								autocomplete="current-password"
								autofocus
								required
								bind:value={password}
								aria-invalid={signIn.isError ? true : undefined}
							/>
						</Field.Field>
						<Button type="submit" size="lg" disabled={signIn.isPending}>
							{#if signIn.isPending}
								<Spinner data-icon="inline-start" />
							{/if}
							Sign in
						</Button>
					</Field.Group>
				</form>
			{/if}
		</Empty.Content>
	</Empty.Root>
{:else if !session.isPending}
	<!-- Also when the session cannot be loaded, the pages show their own errors. -->
	{@render children()}
{/if}
