<script lang="ts">
	import Select from '$lib/components/Select.svelte'
	import { page } from '$app/state'
	import { getFirstDayOfTheYear } from '$lib/utils'
	import { parseDate, type DateValue } from '@internationalized/date'
	import DatePicker from './DatePicker.svelte'
	import { PersistedState } from 'runed'
	import * as z from 'zod/mini'

	const FiltersSchema = z.object({
		startDate: z.custom<DateValue>(),
		endDate: z.custom<DateValue>(),
		sortBy: z.enum(['amount', 'date']),
		sortType: z.enum(['asc', 'desc']),
		tags: z.string()
	})
	type Filters = z.infer<typeof FiltersSchema>

	const filters = new PersistedState<Filters>('filters', {
		startDate: getFirstDayOfTheYear().toISOString(),
		endDate: new Date().toISOString(),
		sortBy: 'date',
		sortType: 'desc',
		tags: ''
	})

	const options = page.data.tags?.map((t: string) => ({ label: t, value: t })) || []
	let selectedOptions: string[] = $state(filters.current?.tags ? filters.current?.tags?.split(',') : [])

	let parsedStartDate = $derived(parseDate(filters.current.startDate))
	let parsedEndDate = $derived(parseDate(filters.current.endDate))
</script>

<form action="filter">
	<div class="m-b-4">
		<label class="text-3 text-text/90 m-b-1.5 block select-none" for="tags">Tags</label>
		<Select
			multiple
			bind:value={selectedOptions}
			{options}
			placeholder="Pick tags to view..."
			onSelect={() => {
				filters.current.tags = selectedOptions.toString()
			}}
		/>
	</div>

	<div class="m-b-4">
		<DatePicker label="Starting from" bind:value={parsedStartDate} />
	</div>
	<div class="m-b-4">
		<DatePicker label="Until" bind:value={parsedEndDate} />
	</div>

	<div class="transition-all {page.route.id !== '/app' && 'pointer-events-none opacity-50 '}">
		<h3 class="text-14px fw-500 m-t-8 m-b-2">
			Sorting Options <span class="i-tabler-sort-descending text-5 float-right"></span>
		</h3>

		<label class="text-3 text-text/90 m-b-1.5 block select-none" for="sort-by">Sort By</label>
		<span class="m-b-4 flex items-center justify-between gap-4">
			<div class="w-[calc(100%-1rem-48px)] grow">
				<Select
					bind:value={filters.current.sortBy}
					options={[
						{ label: 'Date', value: 'date' },
						{ label: 'Amount', value: 'amount' }
					]}
				/>
			</div>

			<button
				class="bg-fields hover:bg-muted active:bg-primary transition-duration-200 hover:scale-103 active:scale-97 rounded-1 h-12 w-12 shrink-0 transition-all"
				type="button"
				title="Sort type"
				aria-label="toggle sort type"
				onclick={() => {
					if (!filters.current.sortType) {
						filters.current.sortType = 'asc'
						return
					}
					if (filters.current.sortType === 'asc') filters.current.sortType = 'desc'
					else if (filters.current.sortType === 'desc') filters.current.sortType = 'asc'
				}}
			>
				<div class="i-tabler-arrows-sort text-5 text-text"></div>
			</button>
		</span>
	</div>
</form>
