<script lang="ts">
	import { onMount } from 'svelte';

	type Filter = 'all' | 'active' | 'completed';
	type Sort = 'recent' | 'oldest' | 'a-z' | 'z-a' | 'status';

	type Todo = {
		id: string;
		title: string;
		completed: boolean;
		createdAt: number;
		updatedAt: number;
	};

	type TodoAction =
		| { type: 'setDraft'; value: string }
		| { type: 'add' }
		| { type: 'toggle'; id: string }
		| { type: 'remove'; id: string }
		| { type: 'setFilter'; value: Filter }
		| { type: 'setSort'; value: Sort }
		| { type: 'setQuery'; value: string }
		| { type: 'toggleAllVisible' }
		| { type: 'clearCompleted' }
		| { type: 'startEdit'; id: string }
		| { type: 'setEditDraft'; value: string }
		| { type: 'saveEdit' }
		| { type: 'cancelEdit' };

	type ViewState = {
		total: number;
		completed: number;
		active: number;
		allDone: boolean;
		visible: Todo[];
		hasCompleted: boolean;
	};

	const STORAGE_KEY = 'sveltekit-large-todo-state-v1';

	let todos: Todo[] = [];
	let draft = '';
	let query = '';
	let filter: Filter = 'all';
	let sort: Sort = 'recent';
	let editingId = '';
	let editDraft = '';
	let error = '';
	let mounted = false;

	let view: ViewState = {
		total: 0,
		completed: 0,
		active: 0,
		allDone: false,
		visible: [],
		hasCompleted: false
	};

	function computeViewState(source: Todo[], currentFilter: Filter, currentSort: Sort, currentQuery: string): ViewState {
		const normalizedQuery = currentQuery.trim().toLowerCase();
		const filtered = source.filter((todo) => {
			const passFilter =
				currentFilter === 'all'
					? true
					: currentFilter === 'active'
						? !todo.completed
						: todo.completed;
			const passQuery = normalizedQuery === '' ? true : todo.title.toLowerCase().includes(normalizedQuery);
			return passFilter && passQuery;
		});
		const sorted = [...filtered].sort((a, b) => {
			if (currentSort === 'oldest') return a.createdAt - b.createdAt;
			if (currentSort === 'a-z') return a.title.localeCompare(b.title);
			if (currentSort === 'z-a') return b.title.localeCompare(a.title);
			if (currentSort === 'status') {
				if (a.completed === b.completed) return b.updatedAt - a.updatedAt;
				return Number(a.completed) - Number(b.completed);
			}
			return b.createdAt - a.createdAt;
		});
		const completed = source.reduce((count, todo) => count + Number(todo.completed), 0);
		const total = source.length;
		return {
			total,
			completed,
			active: total - completed,
			allDone: total > 0 && completed === total,
			visible: sorted,
			hasCompleted: completed > 0
		};
	}

	function normalizeTitle(input: string): string {
		return input.replace(/\s+/g, ' ').trim();
	}

	function createTodo(title: string): Todo {
		const now = Date.now();
		return {
			id: typeof crypto !== 'undefined' && 'randomUUID' in crypto ? crypto.randomUUID() : `${now}-${Math.random()}`,
			title,
			completed: false,
			createdAt: now,
			updatedAt: now
		};
	}

	function persistTodos(source: Todo[]): void {
		if (!mounted) return;
		localStorage.setItem(STORAGE_KEY, JSON.stringify(source));
	}

	function dispatch(action: TodoAction): void {
		error = '';
		if (action.type === 'setDraft') {
			draft = action.value;
			return;
		}
		if (action.type === 'setQuery') {
			query = action.value;
			view = computeViewState(todos, filter, sort, query);
			return;
		}
		if (action.type === 'setFilter') {
			filter = action.value;
			view = computeViewState(todos, filter, sort, query);
			return;
		}
		if (action.type === 'setSort') {
			sort = action.value;
			view = computeViewState(todos, filter, sort, query);
			return;
		}
		if (action.type === 'setEditDraft') {
			editDraft = action.value;
			return;
		}
		if (action.type === 'startEdit') {
			const item = todos.find((todo) => todo.id === action.id);
			if (!item) return;
			editingId = action.id;
			editDraft = item.title;
			return;
		}
		if (action.type === 'cancelEdit') {
			editingId = '';
			editDraft = '';
			return;
		}
		if (action.type === 'saveEdit') {
			if (!editingId) return;
			const nextTitle = normalizeTitle(editDraft);
			if (!nextTitle) {
				error = 'A todo title cannot be empty.';
				return;
			}
			todos = todos.map((todo) =>
				todo.id === editingId ? { ...todo, title: nextTitle, updatedAt: Date.now() } : todo
			);
			editingId = '';
			editDraft = '';
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
			return;
		}
		if (action.type === 'add') {
			const normalized = normalizeTitle(draft);
			if (!normalized) {
				error = 'Write something before adding a todo.';
				return;
			}
			todos = [createTodo(normalized), ...todos];
			draft = '';
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
			return;
		}
		if (action.type === 'toggle') {
			todos = todos.map((todo) =>
				todo.id === action.id ? { ...todo, completed: !todo.completed, updatedAt: Date.now() } : todo
			);
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
			return;
		}
		if (action.type === 'remove') {
			todos = todos.filter((todo) => todo.id !== action.id);
			if (editingId === action.id) {
				editingId = '';
				editDraft = '';
			}
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
			return;
		}
		if (action.type === 'toggleAllVisible') {
			const visibleIds = new Set(view.visible.map((todo) => todo.id));
			const shouldMarkComplete = view.visible.some((todo) => !todo.completed);
			todos = todos.map((todo) =>
				visibleIds.has(todo.id)
					? { ...todo, completed: shouldMarkComplete, updatedAt: Date.now() }
					: todo
			);
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
			return;
		}
		if (action.type === 'clearCompleted') {
			todos = todos.filter((todo) => !todo.completed);
			if (editingId && !todos.some((todo) => todo.id === editingId)) {
				editingId = '';
				editDraft = '';
			}
			view = computeViewState(todos, filter, sort, query);
			persistTodos(todos);
		}
	}

	function onAddSubmit(event: SubmitEvent): void {
		event.preventDefault();
		dispatch({ type: 'add' });
	}

	onMount(() => {
		const raw = localStorage.getItem(STORAGE_KEY);
		if (raw) {
			try {
				const parsed = JSON.parse(raw) as Todo[];
				todos = Array.isArray(parsed)
					? parsed
							.filter((todo) => todo && typeof todo.title === 'string' && typeof todo.id === 'string')
							.map((todo) => ({
								id: todo.id,
								title: normalizeTitle(todo.title),
								completed: Boolean(todo.completed),
								createdAt: typeof todo.createdAt === 'number' ? todo.createdAt : Date.now(),
								updatedAt: typeof todo.updatedAt === 'number' ? todo.updatedAt : Date.now()
							}))
					: [];
			} catch {
				todos = [];
			}
		}
		view = computeViewState(todos, filter, sort, query);
		mounted = true;
	});
</script>

<svelte:head>
	<title>Large Todo | SvelteKit</title>
	<meta name="description" content="Todo list application built with SvelteKit" />
</svelte:head>

<main class="app-shell">
	<section class="card">
		<header class="header">
			<p class="eyebrow">SvelteKit</p>
			<h1>Todo List</h1>
			<p class="subtle">Single-page todo app with large consolidated logic and no duplicated behavior paths.</p>
		</header>

		<form class="composer" on:submit={onAddSubmit}>
			<input
				type="text"
				placeholder="Add a task..."
				value={draft}
				on:input={(event) => dispatch({ type: 'setDraft', value: (event.currentTarget as HTMLInputElement).value })}
			/>
			<button type="submit">Add</button>
		</form>
		{#if error}
			<p class="error">{error}</p>
		{/if}

		<section class="toolbar">
			<label>
				<span>Search</span>
				<input
					type="search"
					placeholder="Filter text..."
					value={query}
					on:input={(event) => dispatch({ type: 'setQuery', value: (event.currentTarget as HTMLInputElement).value })}
				/>
			</label>
			<label>
				<span>Filter</span>
				<select value={filter} on:change={(event) => dispatch({ type: 'setFilter', value: (event.currentTarget as HTMLSelectElement).value as Filter })}>
					<option value="all">All</option>
					<option value="active">Active</option>
					<option value="completed">Completed</option>
				</select>
			</label>
			<label>
				<span>Sort</span>
				<select value={sort} on:change={(event) => dispatch({ type: 'setSort', value: (event.currentTarget as HTMLSelectElement).value as Sort })}>
					<option value="recent">Most Recent</option>
					<option value="oldest">Oldest</option>
					<option value="a-z">A to Z</option>
					<option value="z-a">Z to A</option>
					<option value="status">By Status</option>
				</select>
			</label>
		</section>

		<section class="actions">
			<button type="button" on:click={() => dispatch({ type: 'toggleAllVisible' })} disabled={view.visible.length === 0}>
				Toggle All Visible
			</button>
			<button type="button" on:click={() => dispatch({ type: 'clearCompleted' })} disabled={!view.hasCompleted}>
				Clear Completed
			</button>
		</section>

		<section class="stats">
			<p><strong>{view.total}</strong> total</p>
			<p><strong>{view.active}</strong> active</p>
			<p><strong>{view.completed}</strong> completed</p>
		</section>

		{#if view.visible.length === 0}
			<p class="empty">No todos match your current filters.</p>
		{:else}
			<ul class="list">
				{#each view.visible as todo (todo.id)}
					<li class:completed={todo.completed}>
						{#if editingId === todo.id}
							<div class="edit-row">
								<input
									type="text"
									value={editDraft}
									on:input={(event) => dispatch({ type: 'setEditDraft', value: (event.currentTarget as HTMLInputElement).value })}
									on:keydown={(event) => {
										if (event.key === 'Enter') dispatch({ type: 'saveEdit' });
										if (event.key === 'Escape') dispatch({ type: 'cancelEdit' });
									}}
								/>
								<button type="button" on:click={() => dispatch({ type: 'saveEdit' })}>Save</button>
								<button type="button" class="ghost" on:click={() => dispatch({ type: 'cancelEdit' })}>Cancel</button>
							</div>
						{:else}
							<label class="item-main">
								<input type="checkbox" checked={todo.completed} on:change={() => dispatch({ type: 'toggle', id: todo.id })} />
								<span>{todo.title}</span>
							</label>
							<div class="item-actions">
								<button type="button" class="ghost" on:click={() => dispatch({ type: 'startEdit', id: todo.id })}>Edit</button>
								<button type="button" class="danger" on:click={() => dispatch({ type: 'remove', id: todo.id })}>Delete</button>
							</div>
						{/if}
					</li>
				{/each}
			</ul>
		{/if}
	</section>
</main>

<style>
	:global(body) {
		margin: 0;
		font-family: 'Avenir Next', 'Segoe UI', sans-serif;
		background: linear-gradient(135deg, #f2f5ff 0%, #fef7ef 100%);
		color: #10213a;
	}

	.app-shell {
		min-height: 100vh;
		display: grid;
		place-items: center;
		padding: 1.5rem;
	}

	.card {
		width: min(52rem, 100%);
		background: rgba(255, 255, 255, 0.88);
		backdrop-filter: blur(8px);
		border: 1px solid #d8e2f4;
		border-radius: 1rem;
		padding: 1.25rem;
		box-shadow: 0 1.2rem 2.8rem rgba(16, 33, 58, 0.12);
		display: grid;
		gap: 1rem;
	}

	.header h1 {
		margin: 0.2rem 0;
	}

	.eyebrow {
		margin: 0;
		font-size: 0.75rem;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: #4d617f;
	}

	.subtle {
		margin: 0;
		color: #4d617f;
	}

	.composer,
	.toolbar,
	.actions,
	.stats,
	.edit-row,
	.item-actions,
	.item-main {
		display: flex;
		gap: 0.65rem;
		align-items: center;
	}

	.toolbar {
		flex-wrap: wrap;
	}

	.toolbar label {
		display: grid;
		gap: 0.35rem;
	}

	input,
	select,
	button {
		font: inherit;
	}

	input,
	select {
		border: 1px solid #bed0ea;
		background: #fff;
		border-radius: 0.55rem;
		padding: 0.5rem 0.65rem;
		color: inherit;
	}

	.composer input {
		flex: 1;
	}

	button {
		border: 0;
		border-radius: 0.55rem;
		padding: 0.55rem 0.8rem;
		background: #204d9d;
		color: #fff;
		cursor: pointer;
	}

	button:disabled {
		opacity: 0.55;
		cursor: not-allowed;
	}

	button.ghost {
		background: #eaf0fa;
		color: #1b365f;
	}

	button.danger {
		background: #ac2636;
	}

	.stats {
		flex-wrap: wrap;
		color: #4d617f;
	}

	.stats p {
		margin: 0;
	}

	.list {
		list-style: none;
		padding: 0;
		margin: 0;
		display: grid;
		gap: 0.6rem;
	}

	.list li {
		display: grid;
		grid-template-columns: 1fr auto;
		gap: 0.65rem;
		align-items: center;
		border: 1px solid #dce7f8;
		border-radius: 0.65rem;
		padding: 0.6rem 0.65rem;
		background: #fff;
	}

	.list li.completed .item-main span {
		text-decoration: line-through;
		color: #60748f;
	}

	.error {
		margin: 0;
		color: #b22434;
	}

	.empty {
		margin: 0;
		color: #60748f;
	}

	@media (max-width: 700px) {
		.list li {
			grid-template-columns: 1fr;
		}
	}
</style>
