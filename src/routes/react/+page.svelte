<script lang="ts">
	let testMap = $state(
		new Map<string, number>([
			['first', 0],
			['second', 0],
			['third', 0]
		])
	);

	const getRandomColor = () =>
		`#${Math.floor(Math.random() * 16777215)
			.toString(16)
			.padStart(6, '0')}`;
	let updateIndex = getRandomColor();

	const firstItem = $derived.by(() => {
		console.log(
			`%cupdate pass ${updateIndex}: FIRST`,
			`background-color: ${updateIndex}; color: white; padding: 2px 4px; border-radius: 3px; font-weight: bold;`
		);
		return testMap.get('first');
	});

	const secondItem = $derived.by(() => {
		console.log(
			`%cupdate pass ${updateIndex}: SECOND`,
			`background-color: ${updateIndex}; color: white; padding: 2px 4px; border-radius: 3px; font-weight: bold;`
		);
		return testMap.get('second');
	});

	const thirdItem = $derived.by(() => {
		console.log(
			`%cupdate pass ${updateIndex}: THIRD`,
			`background-color: ${updateIndex}; color: white; padding: 2px 4px; border-radius: 3px; font-weight: bold;`
		);
		return testMap.get('third');
	});
</script>

<div class="flex flex-col items-start gap-2 px-8 py-4">
	<h2 class="text-2xl font-bold">the signals test...</h2>
	<p>
		this is the <span class="text-[#0A7EA4]">react</span> way, see the
		<a href="/svelte" class="text-[#FF3E00]">svelte way</a>
	</p>
	<button
		onclick={() => {
			testMap = new Map(testMap).set('first', testMap.get('first')! + 1);
			updateIndex = getRandomColor();
		}}
		class="rounded-md bg-green-500 p-2 text-white"
	>
		firstItem: {firstItem}
	</button>
	<button
		onclick={() => {
			testMap = new Map(testMap).set('second', testMap.get('second')! + 1);
			updateIndex = getRandomColor();
		}}
		class="rounded-md bg-green-500 p-2 text-white"
	>
		secondItem: {secondItem}
	</button>
	<button
		onclick={() => {
			testMap = new Map(testMap).set('third', testMap.get('third')! + 1);
			updateIndex = getRandomColor();
		}}
		class="rounded-md bg-green-500 p-2 text-white"
	>
		thirdItem: {thirdItem}
	</button>

	<button
		class="rounded-md bg-blue-500 p-2 text-white"
		onclick={() => {
			testMap = new Map(testMap)
				.set('first', testMap.get('first')! + 1)
				.set('second', testMap.get('second')! + 1)
				.set('third', testMap.get('third')! + 1);
			updateIndex = getRandomColor();
		}}>update everything</button
	>
</div>
