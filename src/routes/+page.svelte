<script lang="ts">
	import { onMount, tick } from 'svelte';

	// ── Content ──────────────────────────────────────────────────────────────────
	// Edit this object to make the portfolio yours
	const CONTENT = {
		user: 'Zlatovlas',
		host: 'portfolio',
		name: 'Marian Pascal Pecqueur',
		handle: 'Zlatovlas',
		role: 'Software Developer',
		location: 'Pardubice, Czechia (UTC+1)',
		status: 'open to opportunities',
		bio: [
			'passionate software engineer with a strong foundation in backend,',
			'systems-level programming, and full-stack development.',
			'',
			'i like digging close to the metal — custom databases, kernels, compilers.',
			'currently building strnadi.cz with charles university.',
			'arch linux user (btw).',
			'',
			'fluent in english (C1), basic French, native czech speaker.'
		],
		skills: {
			languages: ['c', 'c++', 'c#', 'rust', 'go', 'typescript', 'php', 'dart', 'sql'],
			mobile:    ['flutter', 'dart'],
			backend:   ['php', 'sql', 'rust', 'go', 'nestjs'],
			tools:     ['git', 'neovim', 'jetbrains ides', 'linux cli', 'aws', 'docker'],
			systems:   ['arch linux', 'pop os', 'ubuntu', 'macos'],
			interests: ['os dev', 'database internals', 'system design', 'compilers']
		} as Record<string, string[]>,
		projects: [
			{
				slug: 'rustdb',
				name: 'rustdb',
				tagline: 'custom database engine with paging system and SQL parser',
				stars: 0,
				lang: 'rust + go',
				year: 2024,
				url: 'https://github.com/Zlatovlaska11',
				body: [
					'a database engine built from scratch in rust with a custom paging',
					'system and sql query parser.',
					'',
					'supports insert, create, and select. also wrote a go client library',
					'for seamless database interaction.',
					'',
					'→ github.com/Zlatovlaska11'
				]
			},
			{
				slug: 'zsnip',
				name: 'zsnip',
				tagline: 'neovim plugin for saving and browsing code snippets via telescope',
				stars: 0,
				lang: 'lua',
				year: 2025,
				url: 'https://github.com/Zlatovlaska11/zsnip',
				body: [
					'a lightweight neovim plugin to capture and reuse code snippets',
					'through a telescope picker interface.',
					'',
					'highlight any text and :SnippetSave it. browse everything later',
					'with :SnippetShow. auto-detects filetype, persists to json.',
					'',
					'  <leader>ss  — save selection',
					'  <leader>zs  — show snippets',
					'',
					'→ github.com/Zlatovlaska11/zsnip'
				]
			},
			{
				slug: 'kernel',
				name: 'kernel',
				tagline: 'experimental rust kernel inspired by TempleOS',
				stars: 2,
				lang: 'rust + asm',
				year: 2024,
				url: 'https://github.com/Zlatovlaska11/kernel',
				body: [
					'a temple os-inspired kernel implementing basic os functionality.',
					'',
					'tree-structured filesystem with file creation and directory navigation,',
					'memory management, and basic process scheduling.',
					'',
					'→ github.com/Zlatovlaska11/kernel'
				]
			},
			{
				slug: 'strnadi',
				name: 'strnadi',
				tagline: 'track yellowhammer bird dialects across czechia',
				stars: 6,
				lang: 'flutter',
				year: 2024,
				url: 'https://github.com/Strnadi/Strnadi-Mobile-App',
				body: [
					'ongoing collaboration with charles university in prague to map',
					'yellowhammer bird dialect variations across the country.',
					'',
					'mobile app with audio recording, interactive mapping, and user',
					'management. lead frontend dev in a 4-person team.',
					'',
					'https://github.com/Strnadi/Strnadi-Mobile-App',
					'→ strnadi.cz'
				]
			},
			{
				slug: 'thiswebsite',
				name: 'thiswebsite',
				tagline: "the thing you're looking at right now",
				stars: 0,
				lang: 'svelte',
				year: 2026,
				url: '#',
				body: [
					'yes, this is a project too. a portfolio disguised as a terminal,',
					"or a terminal disguised as a portfolio. depends who's asking.",
					'',
					'source: view-source: this page'
				]
			}
		],
		contacts: {
			email:  'marpecqueur@gmail.com',
			github: 'github.com/Zlatovlaska11',
		} as Record<string, string>,
		now: [
			'→ lead frontend/mobile app dev at strnadi.cz (charles university collab)',
			'→ full-stack dev at DeepVision — php, nette, html/css, js',
			'→ tutoring at DELTA střední škola informatiky, pardubice',
			'→ open to: internships, interesting projects, collaborations'
		]
	};

	// ── Palettes ─────────────────────────────────────────────────────────────────
	type Palette = {
		name: string;
		bg: string;
		panel: string;
		fg: string;
		accent: string;
		accent2: string;
		muted: string;
		err: string;
		link: string;
		caret: string;
	};

	const PALETTES: Record<string, Palette> = {
		matrix: {
			name: 'matrix',
			bg: '#0a0f0a',
			panel: '#0f1610',
			fg: '#c5e8c5',
			accent: '#39ff14',
			accent2: '#7dd87d',
			muted: '#3d5a3d',
			err: '#ff5555',
			link: '#9affe0',
			caret: '#39ff14'
		},
		amber: {
			name: 'amber',
			bg: '#100802',
			panel: '#1a0f04',
			fg: '#ffd29d',
			accent: '#ffb86c',
			accent2: '#e89e5a',
			muted: '#7a5a3a',
			err: '#ff7066',
			link: '#ffe2b8',
			caret: '#ffb86c'
		},
		cyber: {
			name: 'cyberpunk',
			bg: '#0a0a16',
			panel: '#13132a',
			fg: '#d4d4ff',
			accent: '#ff2bd6',
			accent2: '#00e5ff',
			muted: '#4d4d80',
			err: '#ff5577',
			link: '#00e5ff',
			caret: '#ff2bd6'
		},
		solarized: {
			name: 'solarized',
			bg: '#002b36',
			panel: '#073642',
			fg: '#93a1a1',
			accent: '#268bd2',
			accent2: '#b58900',
			muted: '#586e75',
			err: '#dc322f',
			link: '#2aa198',
			caret: '#268bd2'
		},
		dracula: {
			name: 'dracula',
			bg: '#282a36',
			panel: '#21222c',
			fg: '#f8f8f2',
			accent: '#bd93f9',
			accent2: '#50fa7b',
			muted: '#6272a4',
			err: '#ff5555',
			link: '#8be9fd',
			caret: '#bd93f9'
		},
		mono: {
			name: 'monochrome',
			bg: '#0c0c0c',
			panel: '#141414',
			fg: '#d8d8d8',
			accent: '#ffffff',
			accent2: '#a0a0a0',
			muted: '#5a5a5a',
			err: '#e07070',
			link: '#cfcfcf',
			caret: '#ffffff'
		}
	};

	// ── HTML helpers ─────────────────────────────────────────────────────────────
	function esc(s: unknown): string {
		return String(s)
			.replace(/&/g, '&amp;')
			.replace(/</g, '&lt;')
			.replace(/>/g, '&gt;')
			.replace(/"/g, '&quot;');
	}

	function clr(text: string, color: string): string {
		return `<span style="color:${color}">${esc(text)}</span>`;
	}

	function dim(text: string): string {
		return `<span style="opacity:0.55">${esc(text)}</span>`;
	}

	function cmdTok(label: string, cmdStr?: string): string {
		const c = esc(cmdStr ?? label);
		return `<span class="cmd-tok" data-cmd="${c}">${esc(label)}</span>`;
	}

	function alink(href: string, text: string): string {
		return `<a href="${esc(href)}" target="_blank" rel="noreferrer" class="link">${esc(text)}</a>`;
	}

	function ts(d = new Date()): string {
		return (
			String(d.getHours()).padStart(2, '0') +
			':' +
			String(d.getMinutes()).padStart(2, '0') +
			':' +
			String(d.getSeconds()).padStart(2, '0')
		);
	}

	// ── Commands ─────────────────────────────────────────────────────────────────
	function cmdHelp(): string[] {
		return [
			`${clr('available commands', 'var(--accent)')} — try clicking them too`,
			'',
			`  ${cmdTok('help')}          show this message`,
			`  ${cmdTok('about')}         who am i`,
			`  ${cmdTok('whoami')}        the short version`,
			`  ${cmdTok('projects')}      list my projects`,
			`  ${cmdTok('cat &lt;project&gt;', 'cat ')}  read about a project (e.g. ${cmdTok('cat lumen')})`,
			`  ${cmdTok('skills')}        the tech i actually use`,
			`  ${cmdTok('now')}           what i'm doing this week`,
			`  ${cmdTok('contact')}       how to reach me`,
			`  ${cmdTok('ls')}            list files`,
			`  ${cmdTok('neofetch')}      system info`,
			`  ${cmdTok('banner')}        re-print the header`,
			`  ${cmdTok('theme')}         cycle color palette`,
			`  ${cmdTok('clear')}         clear the screen ${dim('(ctrl-l)')}`,
			`  ${cmdTok('exit')}          ;)`
		];
	}

	function cmdWhoami(): string[] {
		return [
			`${clr(CONTENT.handle, 'var(--accent)')}  ${dim('—  ' + CONTENT.role + ', ' + CONTENT.location)}`
		];
	}

	function cmdAbout(): string[] {
		return [
			`${clr('// about ' + CONTENT.handle, 'var(--accent)')}`,
			'',
			...CONTENT.bio.map((l) => esc(l) || '&nbsp;'),
			'',
			`${dim('see also: ')}${cmdTok('projects')} ${cmdTok('skills')} ${cmdTok('now')} ${cmdTok('contact')}`
		];
	}

	function cmdProjects(): string[] {
		const rows = CONTENT.projects.map((p) => {
			const stars = `★ ${p.stars.toLocaleString()}`;
			return [
				`<span class="proj-row">`,
				`<span class="proj-name">${cmdTok(p.name, 'cat ' + p.slug)}</span>`,
				`<span class="proj-lang">${esc(p.lang)}</span>`,
				`<span class="proj-stars">${esc(stars)}</span>`,
				`<span class="proj-year">${dim(String(p.year))}</span>`,
				`<span class="proj-tag">${esc(p.tagline)}</span>`,
				`</span>`
			].join('');
		});
		return [
			`${clr('projects/', 'var(--accent)')}  ${dim('(' + CONTENT.projects.length + ' entries — click a name or ')}${cmdTok('cat &lt;name&gt;', 'cat ')}${dim(')')}`,
			'',
			...rows
		];
	}

	function cmdCat(arg?: string): string[] {
		if (!arg || !arg.trim())
			return [`${clr('cat:', 'var(--err)')} missing operand. try ${cmdTok('cat lumen')}`];
		const p = CONTENT.projects.find((x) => x.slug === arg || x.name === arg);
		if (!p)
			return [
				`${clr('cat:', 'var(--err)')} ${esc(arg)}: no such project. try ${cmdTok('projects')}`
			];
		return [
			`${clr('── ' + p.name + ' ──────────────────────────', 'var(--accent)')}`,
			`${dim('tagline:')}  ${esc(p.tagline)}`,
			`${dim('lang:')}     ${esc(p.lang)}     ${dim('year:')} ${p.year}     ${dim('stars:')} ★ ${p.stars}`,
			`${dim('url:')}      ${p.url === '#' ? esc(p.url) : alink(p.url, p.url)}`,
			'',
			...p.body.map((l) => esc(l) || '&nbsp;')
		];
	}

	function cmdSkills(): string[] {
		const out: string[] = [`${clr('// stack', 'var(--accent)')}`, ''];
		for (const [k, v] of Object.entries(CONTENT.skills)) {
			const vals = v.map((s, i) => (i > 0 ? `${dim(' · ')}${esc(s)}` : esc(s))).join('');
			out.push(`${clr((k + ':').padEnd(12), 'var(--accent2)')}${vals}`);
		}
		return out;
	}

	function cmdNow(): string[] {
		return [
			`${clr('/now', 'var(--accent)')}  ${dim('— updated ' + new Date().toISOString().slice(0, 10))}`,
			'',
			...CONTENT.now.map((l) => esc(l))
		];
	}

	function cmdContact(): string[] {
		const rows = Object.entries(CONTENT.contacts).map(([k, v]) => {
			let valHtml: string;
			if (k === 'email') valHtml = alink('mailto:' + v, v);
			else if (k === 'pgp') valHtml = esc(v);
			else valHtml = alink('https://' + v, v);
			return `${clr(k.padEnd(10), 'var(--accent2)')}${valHtml}`;
		});
		return [
			`${clr('// contact', 'var(--accent)')}`,
			'',
			...rows,
			'',
			dim('fastest path: email. usually reply within 24h.')
		];
	}

	function cmdLs(): string[] {
		return [
			[
				clr('about.md', 'var(--accent)'),
				'  ',
				clr('projects/', 'var(--accent)'),
				'  ',
				clr('skills.json', 'var(--accent)'),
				'  ',
				clr('now.txt', 'var(--accent)'),
				'  ',
				clr('contact.vcf', 'var(--accent)'),
				'  ',
				dim('.bashrc'),
				'  ',
				dim('.ssh/')
			].join('')
		];
	}

	function cmdNeofetch(): string[] {
		const art = [
			'      ___        ',
			'     /   \\       ',
			'    |  o  |      ',
			'    | --- |      ',
			'     \\___/       ',
			'      | |        ',
			'     [___]       '
		];
		const uptime = new Date().getFullYear() - 1995;
		const info: string[][] = [
			[CONTENT.handle, '@', CONTENT.host],
			['─────────────'],
			['os', 'human/linux 5.0'],
			['host', CONTENT.role],
			['uptime', `${uptime} years`],
			['shell', 'zsh 5.9'],
			['editor', 'neovim'],
			['wm', 'yabai + skhd'],
			['theme', ''],
			['status', CONTENT.status]
		];
		return art.map((a, i) => {
			const inf = info[i];
			let infoHtml = '';
			if (inf) {
				if (inf.length === 1) {
					infoHtml = clr(inf[0], 'var(--accent2)');
				} else if (inf.length === 3) {
					infoHtml = `${clr(inf[0], 'var(--accent2)')}${clr(inf[1], 'var(--fg)')}${clr(inf[2], 'var(--accent2)')}`;
				} else {
					const key = (inf[0] + ':').padEnd(8);
					const val = inf[1];
					const extra = inf[0] === 'theme' ? ' ' + cmdTok('theme') : '';
					infoHtml = `${clr(key, 'var(--accent2)')}${esc(val)}${extra}`;
				}
			}
			return `<span class="nf-row">${clr(a, 'var(--accent)')}${infoHtml}</span>`;
		});
	}

	const BANNER_ART = `______
| ___ \\
| |_/ /__  ___ __ _ _ __ ___   __ _
|  __/ _ \\/ __/ _\` | '_ \` _ \\ / _\` |
| | |  __/ (_| (_| | | | | | | (_| |
\\_|  \\___|\\___\\__, |_| |_| |_|\\__,_|
                 | |
                 |_|                 `;

	const ALIASES: Record<string, string> = {
		ll: 'ls',
		'?': 'help',
		h: 'help',
		man: 'help',
		'cat about': 'about',
		'cat about.md': 'about'
	};

	// ── State ─────────────────────────────────────────────────────────────────────
	type HistoryEntry =
		| { id: number; kind: 'in'; time: string; content: string }
		| { id: number; kind: 'out'; time: string; lines: string[] }
		| { id: number; kind: 'banner' }
		| { id: number; kind: 'welcome' };

	let idCounter = 0;
	const nid = () => ++idCounter;

	let themeName = $state('matrix');
	let scanlines = $state(true);
	let crtFlicker = $state(true);
	let fontSize = $state(14);
	let showSidebar = $state(true);

	let history = $state<HistoryEntry[]>([]);
	let inputVal = $state('');
	let cmdHist = $state<string[]>([]);
	let histIdx = $state(-1);
	let booted = $state(false);
	let bootLines = $state<string[]>([]);
	let now = $state(new Date());

	let scrollEl = $state<HTMLElement | null>(null);
	let inputEl = $state<HTMLInputElement | null>(null);

	let palette = $derived(PALETTES[themeName] ?? PALETTES.matrix);

	// ── Boot & clock ─────────────────────────────────────────────────────────────
	onMount(() => {
		const clockId = setInterval(() => (now = new Date()), 1000);

		const lines = [
			'[ ok ] booting portfolio.sh v3.14.15…',
			`[ ok ] mounting /home/${CONTENT.user}  …`,
			'[ ok ] starting interactive shell  …',
			`[ ok ] loading projects/  ……  ${CONTENT.projects.length} entries`,
			`[ ok ] establishing connection to ${CONTENT.handle}@${CONTENT.host}`,
			'[ ok ] welcome, visitor.'
		];

		let i = 0;
		const tick = () => {
			bootLines = [...bootLines, lines[i++]];
			if (i < lines.length) setTimeout(tick, 200 + Math.random() * 200);
			else
				setTimeout(() => {
					booted = true;
					history = [
						{ id: nid(), kind: 'banner' },
						{ id: nid(), kind: 'welcome' }
					];
				}, 400);
		};
		setTimeout(tick, 250);

		return () => clearInterval(clockId);
	});

	// ── Auto-scroll ───────────────────────────────────────────────────────────────
	$effect(() => {
		void history.length;
		void bootLines.length;
		tick().then(() => {
			if (scrollEl) scrollEl.scrollTop = scrollEl.scrollHeight;
		});
	});

	// ── Run command ───────────────────────────────────────────────────────────────
	function runCmd(raw: string) {
		const line = raw.trim();
		if (!line) {
			history = [...history, { id: nid(), kind: 'in', time: ts(), content: '' }];
			return;
		}
		cmdHist = [...cmdHist, line];
		histIdx = -1;

		const resolved = ALIASES[line] ?? line;
		const parts = resolved.split(/\s+/);
		const verb = parts[0];
		const arg = parts.slice(1).join(' ');

		history = [...history, { id: nid(), kind: 'in', time: ts(), content: line }];

		if (verb === 'theme') {
			const keys = Object.keys(PALETTES);
			if (arg && PALETTES[arg]) {
				themeName = arg;
				history = [
					...history,
					{
						id: nid(),
						kind: 'out',
						time: ts(),
						lines: [`theme → ${clr(arg, PALETTES[arg].accent)}`]
					}
				];
			} else if (arg) {
				history = [
					...history,
					{
						id: nid(),
						kind: 'out',
						time: ts(),
						lines: [
							`${clr('theme:', 'var(--err)')} unknown. options: ${keys.join(', ')}`
						]
					}
				];
			} else {
				const idx = keys.indexOf(themeName);
				const next = keys[(idx + 1) % keys.length];
				themeName = next;
				history = [
					...history,
					{
						id: nid(),
						kind: 'out',
						time: ts(),
						lines: [
							`theme → ${clr(next, PALETTES[next].accent)} ${dim('(try: theme &lt;name&gt;)')}`
						]
					}
				];
			}
			return;
		}

		if (verb === 'clear') {
			history = [];
			return;
		}

		let lines: string[];
		switch (verb) {
			case 'help':
				lines = cmdHelp();
				break;
			case 'whoami':
				lines = cmdWhoami();
				break;
			case 'about':
				lines = cmdAbout();
				break;
			case 'projects':
				lines = cmdProjects();
				break;
			case 'cat':
				lines = cmdCat(arg || undefined);
				break;
			case 'skills':
				lines = cmdSkills();
				break;
			case 'now':
				lines = cmdNow();
				break;
			case 'contact':
				lines = cmdContact();
				break;
			case 'ls':
				lines = cmdLs();
				break;
			case 'neofetch':
				lines = cmdNeofetch();
				break;
			case 'banner':
				lines = [
					`<pre class="banner" style="color:var(--accent);margin:0">${esc(BANNER_ART)}</pre>`
				];
				break;
			case 'exit':
				lines = [dim('nice try. you live here now.')];
				break;
			case 'sudo':
				lines = [`${clr('[sudo]', 'var(--err)')} nice try. password incorrect.`];
				break;
			case 'rm':
				lines = [`${clr('rm:', 'var(--err)')} permission denied (and rude)`];
				break;
			default:
				lines = [
					`${clr(esc(verb) + ':', 'var(--err)')} command not found. try ${cmdTok('help')}`
				];
		}

		history = [...history, { id: nid(), kind: 'out', time: ts(), lines }];
	}

	// ── Keyboard ──────────────────────────────────────────────────────────────────
	function onKeyDown(e: KeyboardEvent) {
		if (e.key === 'Enter') {
			runCmd(inputVal);
			inputVal = '';
		} else if (e.key === 'ArrowUp') {
			e.preventDefault();
			if (!cmdHist.length) return;
			const ni = histIdx < 0 ? cmdHist.length - 1 : Math.max(0, histIdx - 1);
			histIdx = ni;
			inputVal = cmdHist[ni];
		} else if (e.key === 'ArrowDown') {
			e.preventDefault();
			if (histIdx < 0) return;
			const ni = histIdx + 1;
			if (ni >= cmdHist.length) {
				histIdx = -1;
				inputVal = '';
			} else {
				histIdx = ni;
				inputVal = cmdHist[ni];
			}
		} else if (e.key === 'l' && e.ctrlKey) {
			e.preventDefault();
			history = [];
		} else if (e.key === 'Tab') {
			e.preventDefault();
			const all = [
				'help', 'about', 'whoami', 'projects', 'cat', 'skills',
				'now', 'contact', 'ls', 'neofetch', 'banner', 'theme', 'clear', 'exit'
			];
			const matches = all.filter((c) => c.startsWith(inputVal));
			if (matches.length === 1) {
				inputVal = matches[0] + ' ';
			} else if (matches.length > 1 && inputVal) {
				history = [
					...history,
					{ id: nid(), kind: 'out', time: ts(), lines: [dim(matches.join('  '))] }
				];
			}
		}
	}

	// ── Click delegation ──────────────────────────────────────────────────────────
	function onTerminalClick(e: MouseEvent) {
		const target = (e.target as HTMLElement).closest('[data-cmd]') as HTMLElement | null;
		if (target?.dataset.cmd) {
			runCmd(target.dataset.cmd);
		}
		inputEl?.focus();
	}
</script>

<svelte:head>
	<title>~/{CONTENT.handle} — {CONTENT.handle}@{CONTENT.host}</title>
</svelte:head>

<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
<div
	class="shell"
	class:scanlines
	class:flicker={crtFlicker}
	style="--bg:{palette.bg};--panel:{palette.panel};--fg:{palette.fg};--accent:{palette.accent};--accent2:{palette.accent2};--muted:{palette.muted};--err:{palette.err};--link:{palette.link};--caret:{palette.caret};--fs:{fontSize}px"
	onclick={() => inputEl?.focus()}
>
	<!-- Top bar -->
	<div class="topbar">
		<div class="topbar-left">
			<span class="dot r"></span>
			<span class="dot y"></span>
			<span class="dot g"></span>
			<span class="tt">{CONTENT.user}@{CONTENT.host}: ~/portfolio — zsh</span>
		</div>
		<div class="topbar-right">
			<span style="opacity:0.55">{now.toDateString()}</span>
			<span style="opacity:0.55;margin-left:12px">{ts(now)}</span>
		</div>
	</div>

	<div class="body">
		<!-- Sidebar -->
		{#if showSidebar}
			<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
			<aside class="sidebar" onclick={(e) => e.stopPropagation()}>
				<div class="side-sect">
					<div class="side-h">NAVIGATION</div>
					{#each ['help', 'about', 'projects', 'skills', 'now', 'contact'] as c}
						<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
						<div class="side-row" onclick={() => { runCmd(c); inputEl?.focus(); }}>
							<span class="side-pre">$</span>
							{c}
						</div>
					{/each}
				</div>
				<div class="side-sect">
					<div class="side-h">PROJECTS</div>
					{#each CONTENT.projects as p}
						<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
						<div class="side-row" onclick={() => { runCmd('cat ' + p.slug); inputEl?.focus(); }}>
							<span class="side-pre">›</span>
							{p.name}
						</div>
					{/each}
				</div>
				<div class="side-sect">
					<div class="side-h">STATUS</div>
					<div class="side-meta">user: <span class="hl">{CONTENT.handle}</span></div>
					<div class="side-meta">loc:  {CONTENT.location}</div>
					<div class="side-meta">tz:   {now.toString().match(/GMT[+-]\d+/)?.[0] ?? 'UTC'}</div>
					<div class="side-meta">status: <span class="ok">● {CONTENT.status}</span></div>
				</div>
			</aside>
		{/if}

		<!-- Main terminal -->
		<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
		<main class="main" bind:this={scrollEl} onclick={onTerminalClick}>
			{#if !booted}
				<div class="boot">
					{#each bootLines as line}
						<div class="boot-line">{line}</div>
					{/each}
					<div class="boot-cursor">█</div>
				</div>
			{:else}
				{#each history as item (item.id)}
					{#if item.kind === 'banner'}
						<pre class="banner" style="color:var(--accent);margin:0">{BANNER_ART}</pre>
					{:else if item.kind === 'welcome'}
						<div class="welcome">
							<div>
								welcome to <span style="color:var(--accent)">{CONTENT.handle}.dev</span> — a
								personal site disguised as a shell.
							</div>
							<div>
								<span style="opacity:0.55">type</span>
								<span class="cmd-tok" data-cmd="help">help</span>
								<span style="opacity:0.55">to see what's here, or click anything in the sidebar.</span>
							</div>
							<div>&nbsp;</div>
						</div>
					{:else if item.kind === 'in'}
						<div class="line in">
							<span class="ts-stamp"><span style="opacity:0.55">{item.time}</span></span>
							<span class="prompt">
								<span class="p-user">{CONTENT.handle}</span><span class="p-at">@</span><span
									class="p-host">{CONTENT.host}</span
								><span class="p-sep">:</span><span class="p-path">~</span><span class="p-tip"
									>$&nbsp;</span
								>
							</span>
							<span class="cmd-echo">{item.content}</span>
						</div>
					{:else if item.kind === 'out'}
						<div class="line out">
							{#each item.lines as line}
								<div class="out-line">{@html line || '&nbsp;'}</div>
							{/each}
						</div>
					{/if}
				{/each}

				<!-- Input row -->
				<div class="prompt-row">
					<span class="prompt">
						<span class="p-user">{CONTENT.handle}</span><span class="p-at">@</span><span
							class="p-host">{CONTENT.host}</span
						><span class="p-sep">:</span><span class="p-path">~</span><span class="p-tip"
							>$&nbsp;</span
						>
					</span>
					<input
						bind:this={inputEl}
						class="input"
						bind:value={inputVal}
						onkeydown={onKeyDown}
						spellcheck="false"
						autocomplete="off"
						autocorrect="off"
						autocapitalize="off"
						autofocus
					/>
					<span class="caret">█</span>
				</div>
			{/if}
		</main>
	</div>

	<!-- Status bar -->
	<div class="statusbar">
		<span class="sb-cell sb-mode">-- NORMAL --</span>
		<span class="sb-cell">~/portfolio</span>
		<span class="sb-cell">utf-8</span>
		<span class="sb-cell">unix</span>
		<span class="sb-spacer"></span>
		<span class="sb-cell">{palette.name}</span>
		<span class="sb-cell">{history.length} lines</span>
		<span class="sb-cell">{ts(now)}</span>
	</div>
</div>

<style>
	:global(*) {
		box-sizing: border-box;
	}
	:global(html, body) {
		height: 100%;
		margin: 0;
		padding: 0;
		overflow: hidden;
	}
	:global(body) {
		font-family: 'JetBrains Mono', 'Fira Code', 'SF Mono', ui-monospace, Menlo, Consolas,
			monospace;
		font-size: var(--fs, 14px);
		line-height: 1.5;
		background: #000;
		font-feature-settings: 'calt' 1, 'liga' 0;
	}
	:global(::selection) {
		background: var(--accent);
		color: var(--bg);
	}

	/* ── Shell layout ────────────────────────────────────────────────────────── */
	.shell {
		height: 100vh;
		display: flex;
		flex-direction: column;
		background: radial-gradient(ellipse at center, rgba(255, 255, 255, 0.02), transparent 70%),
			var(--bg);
		color: var(--fg);
		position: relative;
		overflow: hidden;
	}

	/* CRT scanlines */
	.scanlines::before {
		content: '';
		position: fixed;
		inset: 0;
		pointer-events: none;
		background: repeating-linear-gradient(
			to bottom,
			rgba(0, 0, 0, 0) 0px,
			rgba(0, 0, 0, 0) 2px,
			rgba(0, 0, 0, 0.12) 3px,
			rgba(0, 0, 0, 0.12) 3px
		);
		z-index: 100;
		mix-blend-mode: multiply;
	}
	.scanlines::after {
		content: '';
		position: fixed;
		inset: 0;
		pointer-events: none;
		background: radial-gradient(ellipse at center, transparent 50%, rgba(0, 0, 0, 0.45) 100%);
		z-index: 99;
	}

	.flicker {
		animation: flicker 6s infinite steps(1);
	}
	@keyframes flicker {
		0%,
		100% {
			filter: brightness(1);
		}
		50% {
			filter: brightness(1);
		}
		50.5% {
			filter: brightness(1.05);
		}
		51% {
			filter: brightness(0.92);
		}
		51.5% {
			filter: brightness(1);
		}
		82% {
			filter: brightness(1);
		}
		82.3% {
			filter: brightness(0.85);
		}
		82.6% {
			filter: brightness(1);
		}
	}

	/* ── Top bar ─────────────────────────────────────────────────────────────── */
	.topbar {
		height: 28px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0 12px;
		background: var(--panel);
		border-bottom: 1px solid rgba(255, 255, 255, 0.06);
		flex-shrink: 0;
		font-size: 12px;
	}
	.topbar-left {
		display: flex;
		align-items: center;
		gap: 8px;
	}
	.topbar-right {
		display: flex;
		align-items: center;
		opacity: 0.7;
	}
	.dot {
		width: 11px;
		height: 11px;
		border-radius: 50%;
		display: inline-block;
	}
	.dot.r {
		background: #ff5f57;
	}
	.dot.y {
		background: #febc2e;
	}
	.dot.g {
		background: #28c840;
	}
	.tt {
		opacity: 0.7;
		margin-left: 10px;
	}

	/* ── Body ────────────────────────────────────────────────────────────────── */
	.body {
		flex: 1;
		display: flex;
		min-height: 0;
	}

	/* ── Sidebar ─────────────────────────────────────────────────────────────── */
	.sidebar {
		width: 240px;
		background: var(--panel);
		border-right: 1px solid rgba(255, 255, 255, 0.05);
		padding: 16px 0;
		overflow-y: auto;
		flex-shrink: 0;
	}
	.side-sect {
		padding: 4px 14px 18px;
	}
	.side-h {
		font-size: 10px;
		letter-spacing: 0.12em;
		color: var(--muted);
		text-transform: uppercase;
		padding: 6px 4px 8px;
		border-bottom: 1px dashed rgba(255, 255, 255, 0.06);
		margin-bottom: 6px;
	}
	.side-row {
		padding: 3px 6px;
		cursor: pointer;
		border-radius: 3px;
		color: var(--fg);
		display: flex;
		align-items: center;
		gap: 8px;
		font-size: calc(var(--fs) - 1px);
	}
	.side-row:hover {
		background: rgba(255, 255, 255, 0.05);
		color: var(--accent);
	}
	.side-pre {
		color: var(--accent);
		opacity: 0.7;
	}
	.side-meta {
		font-size: calc(var(--fs) - 2px);
		padding: 1px 6px;
		color: var(--accent2);
		opacity: 0.85;
	}
	.side-meta :global(.hl) {
		color: var(--accent);
	}
	.side-meta :global(.ok) {
		color: var(--accent);
	}

	/* ── Main area ───────────────────────────────────────────────────────────── */
	.main {
		flex: 1;
		overflow-y: auto;
		padding: 16px 22px 8px;
		min-width: 0;
		scroll-behavior: smooth;
	}
	.main::-webkit-scrollbar {
		width: 8px;
	}
	.main::-webkit-scrollbar-thumb {
		background: rgba(255, 255, 255, 0.1);
		border-radius: 4px;
	}

	/* ── Boot sequence ───────────────────────────────────────────────────────── */
	.boot {
		font-size: var(--fs);
		color: var(--accent2);
		padding: 8px 0;
	}
	.boot-line {
		white-space: pre;
		animation: typeIn 0.3s ease;
	}
	.boot-cursor {
		display: inline-block;
		color: var(--caret);
		animation: blink 1s infinite step-start;
	}
	@keyframes typeIn {
		from {
			opacity: 0;
			transform: translateX(-4px);
		}
		to {
			opacity: 1;
			transform: translateX(0);
		}
	}
	@keyframes blink {
		50% {
			opacity: 0;
		}
	}

	/* ── Banner ──────────────────────────────────────────────────────────────── */
	:global(.banner) {
		font-family: inherit;
		font-size: calc(var(--fs) - 2px);
		line-height: 1.1;
		text-shadow: 0 0 8px currentColor;
		white-space: pre;
		margin: 4px 0 12px;
	}

	/* ── Welcome ─────────────────────────────────────────────────────────────── */
	.welcome {
		margin: 4px 0 14px;
	}

	/* ── History lines ───────────────────────────────────────────────────────── */
	.line {
		margin: 2px 0;
	}
	.line.in {
		display: flex;
		align-items: baseline;
		gap: 8px;
		flex-wrap: wrap;
	}
	.ts-stamp {
		font-size: calc(var(--fs) - 2px);
	}
	.cmd-echo {
		color: var(--fg);
	}
	:global(.out-line) {
		white-space: pre-wrap;
		word-wrap: break-word;
	}

	/* ── Prompt ──────────────────────────────────────────────────────────────── */
	.prompt {
		white-space: nowrap;
		display: inline-flex;
		align-items: baseline;
	}
	.p-user {
		color: var(--accent);
	}
	.p-at {
		color: var(--muted);
	}
	.p-host {
		color: var(--accent2);
	}
	.p-sep {
		color: var(--muted);
	}
	.p-path {
		color: var(--link);
	}
	.p-tip {
		color: var(--accent);
		margin-left: 4px;
	}

	.prompt-row {
		display: flex;
		align-items: baseline;
		margin-top: 4px;
	}
	.input {
		flex: 1;
		background: transparent;
		border: none;
		outline: none;
		color: var(--fg);
		font: inherit;
		font-size: var(--fs);
		caret-color: transparent;
		padding: 0;
		margin: 0;
		min-width: 0;
	}
	.caret {
		display: inline-block;
		color: var(--caret);
		margin-left: -10px;
		animation: blink 1.1s infinite step-start;
		text-shadow: 0 0 8px currentColor;
		pointer-events: none;
	}

	/* ── Clickable command tokens ────────────────────────────────────────────── */
	:global(.cmd-tok) {
		color: var(--accent);
		cursor: pointer;
		padding: 0 2px;
		border-radius: 2px;
		transition: background 0.15s;
	}
	:global(.cmd-tok:hover) {
		background: rgba(57, 255, 20, 0.12);
		text-shadow: 0 0 8px currentColor;
	}

	/* ── Links ───────────────────────────────────────────────────────────────── */
	:global(.link) {
		color: var(--link);
		text-decoration: underline;
		text-decoration-style: dotted;
		text-underline-offset: 3px;
	}
	:global(.link:hover) {
		color: var(--accent);
	}

	/* ── Projects table ──────────────────────────────────────────────────────── */
	:global(.proj-row) {
		display: grid;
		grid-template-columns: 130px 100px 90px 60px 1fr;
		gap: 8px;
		padding: 1px 0;
	}
	:global(.proj-row:hover) {
		background: rgba(255, 255, 255, 0.03);
	}
	:global(.proj-name) {
		color: var(--accent);
	}
	:global(.proj-lang) {
		color: var(--accent2);
	}
	:global(.proj-stars) {
		color: var(--fg);
		opacity: 0.8;
	}
	:global(.proj-year) {
		color: var(--fg);
		opacity: 0.6;
	}
	:global(.proj-tag) {
		color: var(--fg);
		opacity: 0.85;
	}

	/* ── Neofetch ────────────────────────────────────────────────────────────── */
	:global(.nf-row) {
		display: flex;
		gap: 14px;
		white-space: pre;
	}

	/* ── Status bar ──────────────────────────────────────────────────────────── */
	.statusbar {
		display: flex;
		align-items: center;
		height: 22px;
		background: var(--accent);
		color: var(--bg);
		font-size: 11px;
		font-weight: 600;
		flex-shrink: 0;
		letter-spacing: 0.04em;
	}
	.sb-cell {
		padding: 0 10px;
		height: 100%;
		display: flex;
		align-items: center;
		border-right: 1px solid rgba(0, 0, 0, 0.18);
	}
	.sb-mode {
		background: rgba(0, 0, 0, 0.25);
		color: var(--accent);
	}
	.sb-spacer {
		flex: 1;
	}

	/* ── Mobile ──────────────────────────────────────────────────────────────── */
	@media (max-width: 700px) {
		.sidebar {
			display: none;
		}
		.main {
			padding: 12px 14px;
		}
		:global(.banner) {
			font-size: 9px;
		}
		:global(.proj-row) {
			grid-template-columns: 1fr;
			border-left: 2px solid var(--accent);
			padding-left: 8px;
			margin: 6px 0;
		}
	}

	@media (max-width: 800px) and (min-width: 701px) {
		:global(.proj-row) {
			grid-template-columns: 130px 80px 80px 1fr;
		}
		:global(.proj-year) {
			display: none;
		}
	}
</style>
