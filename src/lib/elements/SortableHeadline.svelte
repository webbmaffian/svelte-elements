<script module>
	import { VERSION } from '@sveltejs/kit';

	/**
	 * @typedef {{ sort: string, order: 'asc' | 'desc' }} SortState
	 */

	// SvelteKit 3 replaced `replaceState`/`keepFocus` with `replace`/`reset` (and throws on
	// `keepFocus` in dev), while SvelteKit 2 ignores the new options. Pick the right set.
	/** @type {any} */
	const gotoOptions =
		parseInt(VERSION) >= 3
			? { replace: true, reset: false }
			: { replaceState: true, keepFocus: true };
</script>

<script>
	import { goto } from '$app/navigation';
	import { page } from '$app/state';
	import { ArrowDown } from '@lucide/svelte';

	/** @type {{
	 * name: string;
	 * updateParam?: boolean;
	 * currentOrderBy?: string | null;
	 * currentOrder?: 'asc' | 'desc' | null;
	 * classes?: string | null;
	 * onsort?: (state: SortState) => void;
	 * children?: import('svelte').Snippet;
	}} */
	let {
		name,
		updateParam = true,
		currentOrderBy = null,
		currentOrder = null,
		classes = null,
		onsort,
		children
	} = $props();

	/** @type {SortState['order'][]} */
	const orders = ['asc', 'desc'];

	const active = $derived((currentOrderBy || page.url.searchParams.get('sort')) === name);
	const desc = $derived(
		!active || (page.url.searchParams.get('order') || currentOrder) === 'desc'
	);

	function updateSort() {
		const newState = {
			sort: name,
			order: orders[+!desc] // <- This will flip the boolean and convert it to 1 or 0, which both are valid array positions.
		};

		onsort?.(newState);

		if (updateParam) {
			updateQueryParam(page, newState);
		}
	}

	/**
	 * @param {typeof page} page
	 * @param {string | Record<string, any>} key
	 * @param {String[]|String} [val]
	 */
	function updateQueryParam(page, key, val) {
		const searchParams = new URLSearchParams(page.url.search);

		if (typeof key === 'object') {
			for (const k in key) {
				const v = Array.isArray(key[k]) ? key[k].join(',') : key[k];

				if ((Array.isArray(v) && v.length) || v) {
					searchParams.set(k, v);
				} else {
					searchParams.delete(k);
				}
			}
		} else {
			if (Array.isArray(val)) {
				val = val.join(',');
			}

			val = '' + val;

			if (val.length) {
				searchParams.set(key, val);
			} else {
				searchParams.delete(key);
			}
		}

		return goto('?' + searchParams.toString(), gotoOptions);
	}
</script>

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
<p class={[classes, { active, desc }]} onclick={updateSort}>
	{@render children?.()}
	<ArrowDown size="24" color="currentColor" />
</p>

<style lang="scss">
	p {
		display: inline-flex;
		gap: calc(var(--wme-table-space) * 0.5);
		align-items: center;
		cursor: pointer;
		transition: color calc(var(--wme-table-transition-duration) * 1.33);
		white-space: nowrap;
		text-overflow: ellipsis;
		overflow: hidden;
		color: var(--wme-table-color-text);

		:global(svg) {
			display: block;
			width: 16px;
			height: 24px;
			visibility: hidden;
			opacity: 0;
			transition:
				transform var(--wme-table-transition-duration),
				opacity var(--wme-table-transition-duration);
		}

		&.active {
			color: var(--wme-table-color-sort);

			:global(svg) {
				visibility: visible;
				opacity: 1;
				transition:
					transform var(--wme-table-transition-duration),
					opacity var(--wme-table-transition-duration);
			}
		}

		&.desc {
			:global(svg) {
				transform: rotate(180deg);
			}
		}

		&:hover {
			color: var(--wme-table-color-text-hover);
		}
	}
</style>
