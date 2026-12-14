<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gno.land &amp; AtomOne — Live GitHub Progress Tracker</title>

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Inter & JetBrains Mono Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'ui-monospace', 'SFMono-Regular', 'monospace'],
          },
        },
      },
    };
  </script>

  <style>
    /* Custom subtle scrollbar for dark mode */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #020617;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e293b;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #334155;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans antialiased min-h-screen selection:bg-cyan-500/30 selection:text-cyan-200">
  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-30 bg-slate-950/85 backdrop-blur-md border-b border-slate-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3.5">
        <!-- Brand & Title -->
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500/20 via-cyan-500/20 to-violet-500/20 border border-slate-700/80 flex items-center justify-center shrink-0">
              <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
              </svg>
            </div>
            <div>
              <h1 class="text-base sm:text-lg font-bold tracking-tight text-white leading-tight">
                Gno.land <span class="text-slate-500 font-normal">&amp;</span> AtomOne
              </h1>
              <p class="text-xs text-slate-400">Live GitHub Progress &amp; Priority Tracker</p>
            </div>
          </div>

          <!-- Mobile Rate Limit Badge -->
          <div id="rateLimitBadgeMobile" class="lg:hidden flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-slate-900 border border-slate-800 text-xs font-mono text-slate-300">
            <span class="w-2 h-2 rounded-full bg-slate-500" id="rateDotMobile"></span>
            <span id="rateTextMobile">API: --</span>
          </div>
        </div>

        <!-- View Mode Switcher -->
        <div class="flex items-center bg-slate-900 p-1 rounded-xl border border-slate-800 self-start lg:self-auto w-full sm:w-auto">
          <button
            data-mode="gno"
            class="mode-btn flex-1 sm:flex-none px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition-all flex items-center justify-center gap-1.5"
          >
            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
            Gno.land
          </button>
          <button
            data-mode="atomone"
            class="mode-btn flex-1 sm:flex-none px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition-all flex items-center justify-center gap-1.5"
          >
            <span class="w-2 h-2 rounded-full bg-violet-400"></span>
            AtomOne
          </button>
          <button
            data-mode="compare"
            class="mode-btn flex-1 sm:flex-none px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-medium transition-all flex items-center justify-center gap-1.5"
          >
            <svg class="w-3.5 h-3.5 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 17V7m0 10a2 2 0 01-2 2H5a2 2 0 01-2-2V7a2 2 0 012-2h2a2 2 0 012 2m0 10a2 2 0 002 2h2a2 2 0 002-2M9 7a2 2 0 012-2h2a2 2 0 012 2m0 10V7m0 10a2 2 0 002 2h2a2 2 0 002-2V7a2 2 0 00-2-2h-2a2 2 0 00-2 2" />
            </svg>
            Side-by-Side
          </button>
        </div>

        <!-- Right Controls: Rate Limit, Token Toggle, Refresh -->
        <div class="flex flex-wrap items-center gap-2 sm:gap-2.5">
          <!-- Desktop Rate Limit Badge -->
          <div id="rateLimitBadge" title="GitHub REST API remaining requests" class="hidden lg:flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg bg-slate-900 border border-slate-800 text-xs font-mono text-slate-300">
            <span class="w-2 h-2 rounded-full bg-slate-500" id="rateDot"></span>
            <span id="rateText">API: --</span>
          </div>

          <!-- GitHub Token Collapsible Button -->
          <button
            id="toggleTokenBtn"
            class="px-3 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-800 text-xs font-medium text-slate-300 transition-colors flex items-center gap-1.5"
          >
            <svg class="w-3.5 h-3.5 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z" />
            </svg>
            <span id="tokenBtnLabel">GitHub Token</span>
          </button>

          <!-- Refresh Data Button -->
          <button
            id="refreshBtn"
            class="px-3 py-1.5 rounded-lg bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-500/30 text-xs font-medium text-cyan-300 transition-colors flex items-center gap-1.5"
          >
            <svg id="refreshIcon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
            Refresh Data
          </button>

          <!-- Last Updated Timestamp -->
          <span id="lastUpdated" class="text-[11px] font-mono text-slate-500 ml-auto sm:ml-0">
            Updated: --
          </span>
        </div>
      </div>

      <!-- Collapsible GitHub Token Drawer -->
      <div id="tokenDrawer" class="hidden mt-3 pt-3 border-t border-slate-800/80">
        <div class="flex flex-col sm:flex-row sm:items-center gap-2.5 bg-slate-900/90 border border-slate-800 rounded-xl p-3">
          <div class="flex-1">
            <label for="ghTokenInput" class="block text-xs font-medium text-slate-300 mb-1">
              Optional GitHub Personal Access Token <span class="text-slate-500 font-normal">(stored locally in your browser; boosts limit from 60/hr to 5,000/hr)</span>
            </label>
            <input
              id="ghTokenInput"
              type="password"
              placeholder="ghp_xxxxxxxxxxxxxxxxxxxx or github_pat_..."
              class="w-full px-3 py-1.5 rounded-lg bg-slate-950 border border-slate-700 text-xs font-mono text-slate-200 placeholder-slate-600 focus:outline-none focus:border-cyan-500"
            />
          </div>
          <div class="flex items-center gap-2 sm:self-end">
            <button
              id="saveTokenBtn"
              class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-xs font-medium text-white transition-colors"
            >
              Save &amp; Reload
            </button>
            <button
              id="clearTokenBtn"
              class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs font-medium text-slate-300 transition-colors"
            >
              Clear
            </button>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- Global Rate-Limit Warning Banner (Hidden by default) -->
  <div id="rateLimitBanner" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-4">
    <div class="rounded-xl bg-amber-500/10 border border-amber-500/30 p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
      <div class="flex items-start gap-3">
        <svg class="w-5 h-5 text-amber-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
        </svg>
        <div>
          <h3 class="text-sm font-semibold text-amber-300">GitHub API Rate Limit Reached (403)</h3>
          <p class="text-xs text-amber-200/80 mt-0.5">
            Unauthenticated GitHub requests are limited to 60/hour per IP. Add a free GitHub Personal Access Token (no scopes required for public repos) in the top bar to unlock 5,000 requests/hour.
          </p>
        </div>
      </div>
      <button
        id="openTokenFromBanner"
        class="px-3.5 py-2 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 border border-amber-500/40 text-xs font-semibold text-amber-200 transition-colors shrink-0"
      >
        Add GitHub Token
      </button>
    </div>
  </div>

  <!-- Main Dashboard Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
    <!-- Dynamic Grid Container: 1 col in single mode, 2 cols in compare mode -->
    <div id="dashboardGrid" class="grid grid-cols-1 gap-6">
      <!-- Ecosystem Panels Rendered Dynamically Here -->
    </div>
  </main>

  <!-- Footer -->
  <footer class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 border-t border-slate-900 text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
    <p>Live data fetched directly from the public GitHub REST API (<span class="font-mono text-slate-400">api.github.com</span>).</p>
    <div class="flex items-center gap-4">
      <a href="https://github.com/gnolang" target="_blank" rel="noopener noreferrer" class="hover:text-emerald-400 transition-colors">Gno.land GitHub</a>
      <a href="https://github.com/atomone-hub" target="_blank" rel="noopener noreferrer" class="hover:text-violet-400 transition-colors">AtomOne GitHub</a>
    </div>
  </footer>

  <!-- Application Logic -->
  <script>
    // =========================================================================
    // 1. ECOSYSTEM CONFIGURATION & PRIORITY TAXONOMY
    // =========================================================================
    const ECOSYSTEMS = {
      gno: {
        id: 'gno',
        name: 'Gno.land',
        tagline: 'Deterministic Go Smart Contracts & TM2',
        repos: [
          'gnolang/gno',
          'gnolang/tm2-js-client',
          'gnolang/gno-js-client',
          'gnolang/x402',
          'gnolang/ledger-app-gno',
        ],
        theme: {
          accentText: 'text-emerald-400',
          accentBg: 'bg-emerald-500/15',
          accentBorder: 'border-emerald-500/30',
          barGradient: 'from-emerald-500 to-cyan-400',
          dot: 'bg-emerald-400',
          focusBg: 'bg-emerald-950/40',
          focusBorder: 'border-emerald-500/25',
          tabActive: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/40',
        },
        categories: [
          {
            id: 'gnovm',
            label: 'GnoVM & Language',
            color: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30',
            barColor: 'bg-emerald-500',
            keywords: ['gnovm', 'vm', 'compiler', 'ast', 'stdlib', 'stdlibs', 'transpile', 'precompile', 'typecheck', 'machine', 'opcode', 'eval', 'gnolang'],
          },
          {
            id: 'chain',
            label: 'Chain & Realms',
            color: 'bg-cyan-500/15 text-cyan-300 border-cyan-500/30',
            barColor: 'bg-cyan-500',
            keywords: ['gno.land', 'realm', 'keeper', 'bank', 'storage', 'pkg', 'gnoland', 'genesis', 'gas', 'fee', 'tx', 'auth', 'sdk/vm'],
          },
          {
            id: 'tm2',
            label: 'TM2 & Consensus',
            color: 'bg-sky-500/15 text-sky-300 border-sky-500/30',
            barColor: 'bg-sky-500',
            keywords: ['tm2', 'bft', 'rpc', 'p2p', 'consensus', 'abci', 'mempool', 'amino', 'crypto', 'store', 'iavl', 'bptree'],
          },
          {
            id: 'tooling',
            label: 'Dev Tooling & Web',
            color: 'bg-teal-500/15 text-teal-300 border-teal-500/30',
            barColor: 'bg-teal-400',
            keywords: ['gnoweb', 'gnodev', 'gnokey', 'cli', 'faucet', 'mcp', 'sdk', 'gnopls', 'gnofmt', 'gnodoc', 'x402', 'client', 'ledger', 'js', 'ts'],
          },
          {
            id: 'packages',
            label: 'Packages & Examples',
            color: 'bg-lime-500/15 text-lime-300 border-lime-500/30',
            barColor: 'bg-lime-400',
            keywords: ['examples', 'p/', 'r/', 'boards', 'govdao', 'grc20', 'grc721', 'demo', 'users', 'avl', 'ufmt', 'blog'],
          },
          {
            id: 'docs_ci',
            label: 'Docs & CI',
            color: 'bg-slate-500/20 text-slate-300 border-slate-500/30',
            barColor: 'bg-slate-400',
            keywords: ['docs', 'doc', 'ci', 'test', 'chore', 'readme', 'workflow', 'lint', 'deps', 'build', 'bump', 'github', 'typo'],
          },
        ],
      },
      atomone: {
        id: 'atomone',
        name: 'AtomOne',
        tagline: 'Minimalist, Fork-Resilient Cosmos Hub',
        repos: [
          'atomone-hub/atomone',
          'atomone-hub/atomone-sdk',
          'atomone-hub/atomone-types',
          'atomone-hub/networks',
        ],
        theme: {
          accentText: 'text-violet-400',
          accentBg: 'bg-violet-500/15',
          accentBorder: 'border-violet-500/30',
          barGradient: 'from-violet-500 to-amber-400',
          dot: 'bg-violet-400',
          focusBg: 'bg-violet-950/40',
          focusBorder: 'border-violet-500/25',
          tabActive: 'bg-violet-500/15 text-violet-300 border-violet-500/40',
        },
        categories: [
          {
            id: 'gov',
            label: 'Governance & DAOs',
            color: 'bg-violet-500/15 text-violet-300 border-violet-500/30',
            barColor: 'bg-violet-500',
            keywords: ['gov', 'coredaos', 'coredao', 'dao', 'proposal', 'veto', 'quorum', 'constitution', 'vote', 'steering', 'oversight', 'amendment'],
          },
          {
            id: 'tokenomics',
            label: 'Tokenomics & Fees',
            color: 'bg-amber-500/15 text-amber-300 border-amber-500/30',
            barColor: 'bg-amber-500',
            keywords: ['photon', 'dynamicfee', 'fee', 'mint', 'burn', 'supply', 'atone', 'staking', 'inflation', 'feemarket', 'denom', 'tax'],
          },
          {
            id: 'ibc',
            label: 'IBC & Gno Bridge',
            color: 'bg-fuchsia-500/15 text-fuchsia-300 border-fuchsia-500/30',
            barColor: 'bg-fuchsia-500',
            keywords: ['ibc', '10-gno', 'gno', 'client', 'relayer', 'channel', 'bridge', 'packet', 'ics', 'light-client', 'connection'],
          },
          {
            id: 'core',
            label: 'Core SDK & Consensus',
            color: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30',
            barColor: 'bg-indigo-400',
            keywords: ['sdk', 'cometbft', 'cosmos', 'upgrade', 'ante', 'authz', 'app', 'module', 'genesis', 'network', 'chain', 'state', 'proto', 'types'],
          },
          {
            id: 'security',
            label: 'Security & Fixes',
            color: 'bg-rose-500/15 text-rose-300 border-rose-500/30',
            barColor: 'bg-rose-500',
            keywords: ['fix', 'security', 'vuln', 'audit', 'patch', 'bug', 'panic', 'cve', 'hotfix', 'prevent', 'guard'],
          },
          {
            id: 'docs_ci',
            label: 'Docs, CLI & CI',
            color: 'bg-slate-500/20 text-slate-300 border-slate-500/30',
            barColor: 'bg-slate-400',
            keywords: ['docs', 'doc', 'cli', 'test', 'ci', 'chore', 'swagger', 'readme', 'lint', 'workflow', 'build', 'deps', 'bump', 'release'],
          },
        ],
      },
    };

    // =========================================================================
    // 2. APPLICATION STATE
    // =========================================================================
    const state = {
      mode: 'gno', // 'gno' | 'atomone' | 'compare'
      token: localStorage.getItem('gh_progress_tracker_token') || '',
      rateLimit: { remaining: null, limit: null, reset: null },
      rateLimitHit: false,
      lastUpdated: null,
      ecosystems: {
        gno: {
          selectedRepo: ECOSYSTEMS.gno.repos[0],
          activeTab: 'commits', // 'commits' | 'prs' | 'releases'
          searchQuery: '',
          loading: false,
          error: null,
          data: null,
        },
        atomone: {
          selectedRepo: ECOSYSTEMS.atomone.repos[0],
          activeTab: 'commits',
          searchQuery: '',
          loading: false,
          error: null,
          data: null,
        },
      },
    };

    // =========================================================================
    // 3. UTILITY FUNCTIONS
    // =========================================================================
    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function formatNumber(num) {
      if (num === null || num === undefined) return '--';
      return new Intl.NumberFormat('en-US').format(num);
    }

    function timeAgo(dateString) {
      if (!dateString) return '';
      const date = new Date(dateString);
      const seconds = Math.floor((Date.now() - date.getTime()) / 1000);
      if (seconds < 60) return 'just now';
      const intervals = [
        { label: 'y', seconds: 31536000 },
        { label: 'mo', seconds: 2592000 },
        { label: 'd', seconds: 86400 },
        { label: 'h', seconds: 3600 },
        { label: 'm', seconds: 60 },
      ];
      for (const interval of intervals) {
        const count = Math.floor(seconds / interval.seconds);
        if (count >= 1) return `${count}${interval.label} ago`;
      }
      return 'just now';
    }

    function formatDate(dateString) {
      if (!dateString) return '';
      return new Date(dateString).toLocaleDateString('en-US', {
        month: 'short',
        day: 'numeric',
        year: 'numeric',
      });
    }

    function truncateText(text, maxLen = 200) {
      if (!text) return 'No release notes provided.';
      const cleaned = text.replace(/[#*`>]/g, '').replace(/\s+/g, ' ').trim();
      if (cleaned.length <= maxLen) return cleaned;
      return cleaned.slice(0, maxLen).trim() + '...';
    }

    // Categorize a commit or PR into one of the ecosystem's priority areas
    function classifyItem(ecoId, text, labels = []) {
      const categories = ECOSYSTEMS[ecoId].categories;
      const haystack = `${text} ${labels.join(' ')}`.toLowerCase();

      // Score each category by keyword matches; fallback to Docs & CI (last category)
      let bestCat = categories[categories.length - 1];
      let bestScore = 0;

      for (const cat of categories) {
        let score = 0;
        for (const kw of cat.keywords) {
          if (haystack.includes(kw)) {
            // Give slightly higher weight to conventional commit scope matches like "feat(gnovm):"
            if (haystack.includes(`(${kw})`) || haystack.includes(`${kw}:`)) {
              score += 3;
            } else {
              score += 1;
            }
          }
        }
        if (score > bestScore) {
          bestScore = score;
          bestCat = cat;
        }
      }
      return bestCat;
    }

    // =========================================================================
    // 4. GITHUB API FETCHING
    // =========================================================================
    async function ghFetch(url) {
      const headers = {
        Accept: 'application/vnd.github+json',
      };
      if (state.token) {
        headers.Authorization = `Bearer ${state.token}`;
      }

      const res = await fetch(url, { headers });

      // Update rate limit from response headers
      const remaining = res.headers.get('x-ratelimit-remaining');
      const limit = res.headers.get('x-ratelimit-limit');
      const reset = res.headers.get('x-ratelimit-reset');
      if (remaining !== null && limit !== null) {
        state.rateLimit = {
          remaining: parseInt(remaining, 10),
          limit: parseInt(limit, 10),
          reset: reset ? parseInt(reset, 10) : null,
        };
        updateRateLimitUI();
      }

      if (res.status === 403 && remaining === '0') {
        state.rateLimitHit = true;
        document.getElementById('rateLimitBanner').classList.remove('hidden');
        throw new Error('GitHub API rate limit exceeded (403). Add a personal access token above to continue.');
      }

      if (!res.ok) {
        const errBody = await res.json().catch(() => ({}));
        throw new Error(errBody.message || `GitHub API error (${res.status})`);
      }

      return res.json();
    }

    async function fetchEcosystemData(ecoId) {
      const ecoState = state.ecosystems[ecoId];
      const repo = ecoState.selectedRepo;
      ecoState.loading = true;
      ecoState.error = null;
      renderDashboard();

      try {
        const [repoInfo, commits, prs, releases] = await Promise.all([
          ghFetch(`https://api.github.com/repos/${repo}`),
          ghFetch(`https://api.github.com/repos/${repo}/commits?per_page=30`),
          ghFetch(`https://api.github.com/repos/${repo}/pulls?state=open&sort=updated&direction=desc&per_page=20`),
          ghFetch(`https://api.github.com/repos/${repo}/releases?per_page=10`),
        ]);

        // Process commits: classify + compute 7-day velocity + top contributors
        const sevenDaysAgo = Date.now() - 7 * 24 * 60 * 60 * 1000;
        let commitsLast7d = 0;
        const contributorMap = new Map();

        const processedCommits = commits.map((c) => {
          const firstLine = (c.commit?.message || '').split('\n')[0];
          const dateStr = c.commit?.author?.date || c.commit?.committer?.date;
          if (dateStr && new Date(dateStr).getTime() >= sevenDaysAgo) {
            commitsLast7d++;
          }

          const login = c.author?.login || c.commit?.author?.name || 'Unknown';
          const avatar = c.author?.avatar_url || `https://ui-avatars.com/api/?name=${encodeURIComponent(login)}&background=1e293b&color=cbd5e1`;
          const profileUrl = c.author?.html_url || `https://github.com/${repo}/commits?author=${encodeURIComponent(login)}`;

          if (!contributorMap.has(login)) {
            contributorMap.set(login, { login, avatar, profileUrl, count: 0 });
          }
          contributorMap.get(login).count++;

          const category = classifyItem(ecoId, firstLine);

          return {
            sha: c.sha,
            shortSha: c.sha.slice(0, 7),
            url: c.html_url,
            message: firstLine,
            authorName: login,
            authorAvatar: avatar,
            authorUrl: profileUrl,
            date: dateStr,
            category,
          };
        });

        // Process Open PRs
        const processedPRs = prs.map((pr) => {
          const labelNames = (pr.labels || []).map((l) => l.name);
          const category = classifyItem(ecoId, pr.title, labelNames);
          return {
            number: pr.number,
            title: pr.title,
            url: pr.html_url,
            draft: Boolean(pr.draft),
            authorName: pr.user?.login || 'Unknown',
            authorAvatar: pr.user?.avatar_url || '',
            authorUrl: pr.user?.html_url || '#',
            labels: (pr.labels || []).map((l) => ({ name: l.name, color: l.color || '475569' })),
            updatedAt: pr.updated_at,
            category,
          };
        });

        // Priority Breakdown across latest 30 commits + latest 20 open PRs
        const categoryCounts = {};
        for (const cat of ECOSYSTEMS[ecoId].categories) {
          categoryCounts[cat.id] = { ...cat, count: 0 };
        }
        for (const c of processedCommits) {
          categoryCounts[c.category.id].count++;
        }
        for (const pr of processedPRs) {
          categoryCounts[pr.category.id].count++;
        }

        const totalClassified = processedCommits.length + processedPRs.length || 1;
        const priorities = Object.values(categoryCounts)
          .map((item) => ({
            ...item,
            percent: Math.round((item.count / totalClassified) * 100),
          }))
          .sort((a, b) => b.count - a.count);

        const topContributors = Array.from(contributorMap.values())
          .sort((a, b) => b.count - a.count)
          .slice(0, 5);

        ecoState.data = {
          repoInfo,
          commits: processedCommits,
          prs: processedPRs,
          releases,
          commitsLast7d,
          priorities,
          totalClassified: processedCommits.length + processedPRs.length,
          topContributors,
        };
        ecoState.loading = false;
        state.rateLimitHit = false;
        document.getElementById('rateLimitBanner').classList.add('hidden');
        state.lastUpdated = new Date();
        document.getElementById('lastUpdated').textContent = `Updated: ${state.lastUpdated.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' })}`;
      } catch (err) {
        ecoState.loading = false;
        ecoState.error = err.message || 'Failed to fetch data from GitHub.';
      }

      renderDashboard();
    }

    async function refreshActiveEcosystems() {
      const icon = document.getElementById('refreshIcon');
      icon.classList.add('animate-spin');

      const targets = state.mode === 'compare' ? ['gno', 'atomone'] : [state.mode];
      await Promise.all(targets.map((id) => fetchEcosystemData(id)));

      icon.classList.remove('animate-spin');
    }

    // =========================================================================
    // 5. UI RENDERING
    // =========================================================================
    function updateRateLimitUI() {
      const { remaining, limit } = state.rateLimit;
      if (remaining === null || limit === null) return;

      const text = `API: ${remaining}/${limit}`;
      const dotClass =
        remaining > 15 ? 'bg-emerald-400' : remaining > 5 ? 'bg-amber-400' : 'bg-rose-500';

      ['rateText', 'rateTextMobile'].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.textContent = text;
      });
      ['rateDot', 'rateDotMobile'].forEach((id) => {
        const el = document.getElementById(id);
        if (el) el.className = `w-2 h-2 rounded-full ${dotClass}`;
      });
    }

    function updateModeButtons() {
      document.querySelectorAll('.mode-btn').forEach((btn) => {
        const isActive = btn.dataset.mode === state.mode;
        if (isActive) {
          btn.classList.add('bg-slate-800', 'text-white', 'shadow-sm');
          btn.classList.remove('text-slate-400', 'hover:text-slate-200');
        } else {
          btn.classList.remove('bg-slate-800', 'text-white', 'shadow-sm');
          btn.classList.add('text-slate-400', 'hover:text-slate-200');
        }
      });
    }

    function renderSkeletonPanel(ecoId) {
      const eco = ECOSYSTEMS[ecoId];
      return `
        <section class="rounded-2xl bg-slate-900/70 border border-slate-800 p-5 space-y-5 animate-pulse">
          <div class="flex items-center justify-between gap-3">
            <div class="h-6 w-40 bg-slate-800 rounded-lg"></div>
            <div class="h-8 w-48 bg-slate-800 rounded-lg"></div>
          </div>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
            <div class="h-20 bg-slate-800/80 rounded-xl"></div>
            <div class="h-20 bg-slate-800/80 rounded-xl"></div>
            <div class="h-20 bg-slate-800/80 rounded-xl"></div>
            <div class="h-20 bg-slate-800/80 rounded-xl"></div>
          </div>
          <div class="h-44 bg-slate-800/60 rounded-xl"></div>
          <div class="space-y-2.5">
            <div class="h-12 bg-slate-800/60 rounded-xl"></div>
            <div class="h-12 bg-slate-800/60 rounded-xl"></div>
            <div class="h-12 bg-slate-800/60 rounded-xl"></div>
          </div>
        </section>
      `;
    }

    function renderEcosystemPanel(ecoId) {
      const eco = ECOSYSTEMS[ecoId];
      const ecoState = state.ecosystems[ecoId];
      const theme = eco.theme;

      if (ecoState.loading && !ecoState.data) {
        return renderSkeletonPanel(ecoId);
      }

      // Repo selector options
      const repoOptions = eco.repos
        .map(
          (r) =>
            `<option value="${r}" ${r === ecoState.selectedRepo ? 'selected' : ''}>${r}</option>`
        )
        .join('');

      // Header with Ecosystem Badge + Repo Selector
      const headerHtml = `
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-slate-800/80">
          <div class="flex items-center gap-2.5">
            <span class="w-2.5 h-2.5 rounded-full ${theme.dot} shrink-0"></span>
            <div>
              <div class="flex items-center gap-2">
                <h2 class="text-lg font-bold text-white">${eco.name}</h2>
                <a
                  href="https://github.com/${ecoState.selectedRepo}"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-xs font-mono text-slate-400 hover:text-white transition-colors flex items-center gap-1"
                >
                  ${ecoState.selectedRepo}
                  <svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                  </svg>
                </a>
              </div>
              <p class="text-xs text-slate-400">${eco.tagline}</p>
            </div>
          </div>

          <div class="flex items-center gap-2">
            <label for="repo-select-${ecoId}" class="text-[11px] uppercase tracking-wider text-slate-500 font-semibold">Repo</label>
            <select
              id="repo-select-${ecoId}"
              data-eco="${ecoId}"
              class="repo-select bg-slate-950 border border-slate-700 hover:border-slate-600 rounded-lg px-2.5 py-1.5 text-xs font-mono text-slate-200 focus:outline-none focus:border-cyan-500"
            >
              ${repoOptions}
            </select>
          </div>
        </div>
      `;

      // Error state
      if (ecoState.error) {
        return `
          <section class="rounded-2xl bg-slate-900/90 border border-slate-800 p-5 space-y-4">
            ${headerHtml}
            <div class="rounded-xl bg-rose-500/10 border border-rose-500/30 p-4 text-sm text-rose-200">
              <p class="font-semibold text-rose-300">Unable to load repository data</p>
              <p class="text-xs mt-1 text-rose-200/80">${escapeHtml(ecoState.error)}</p>
            </div>
          </section>
        `;
      }

      const data = ecoState.data;
      if (!data) return renderSkeletonPanel(ecoId);

      // 1. KPI Summary Cards
      const latestRelease = data.releases && data.releases.length > 0 ? data.releases[0] : null;
      const releaseTag = latestRelease ? latestRelease.tag_name : 'No Releases';
      const releaseUrl = latestRelease ? latestRelease.html_url : `https://github.com/${ecoState.selectedRepo}/releases`;

      const kpiHtml = `
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <!-- Latest Release -->
          <a href="${releaseUrl}" target="_blank" rel="noopener noreferrer" class="group rounded-xl bg-slate-950/70 hover:bg-slate-950 border border-slate-800/90 hover:border-slate-700 p-3.5 transition-all">
            <p class="text-[11px] uppercase tracking-wider text-slate-500 font-medium">Latest Release</p>
            <p class="text-sm sm:text-base font-bold font-mono ${theme.accentText} mt-1 truncate group-hover:underline">${escapeHtml(releaseTag)}</p>
            <p class="text-[11px] text-slate-500 mt-0.5">${latestRelease ? timeAgo(latestRelease.published_at) : 'Check tags'}</p>
          </a>

          <!-- Stars & Forks -->
          <div class="rounded-xl bg-slate-950/70 border border-slate-800/90 p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-slate-500 font-medium">Stars &amp; Forks</p>
            <p class="text-sm sm:text-base font-bold text-white mt-1">${formatNumber(data.repoInfo.stargazers_count)} <span class="text-amber-400 text-xs">★</span></p>
            <p class="text-[11px] text-slate-400 mt-0.5">${formatNumber(data.repoInfo.forks_count)} forks</p>
          </div>

          <!-- Open Issues & PRs -->
          <div class="rounded-xl bg-slate-950/70 border border-slate-800/90 p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-slate-500 font-medium">Open Issues / PRs</p>
            <p class="text-sm sm:text-base font-bold text-white mt-1">${formatNumber(data.repoInfo.open_issues_count)}</p>
            <p class="text-[11px] text-slate-400 mt-0.5">${data.prs.length}${data.prs.length === 20 ? '+' : ''} active PRs</p>
          </div>

          <!-- 7-Day Commit Velocity -->
          <div class="rounded-xl bg-slate-950/70 border border-slate-800/90 p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-slate-500 font-medium">7d Velocity</p>
            <p class="text-sm sm:text-base font-bold text-white mt-1">${data.commitsLast7d} <span class="text-xs font-normal text-slate-400">/ ${data.commits.length}</span></p>
            <p class="text-[11px] text-slate-400 mt-0.5">commits in last 7d</p>
          </div>
        </div>
      `;

      // 2. "Where Development is Prioritized" Analytics Section
      const top1 = data.priorities[0];
      const top2 = data.priorities[1];
      const combinedPct = (top1?.percent || 0) + (top2?.percent || 0);

      const priorityBarsHtml = data.priorities
        .map(
          (p) => `
          <div class="space-y-1">
            <div class="flex items-center justify-between text-xs">
              <span class="font-medium text-slate-200">${p.label}</span>
              <span class="font-mono text-slate-400">${p.count} items <span class="text-slate-500">(${p.percent}%)</span></span>
            </div>
            <div class="w-full h-2 rounded-full bg-slate-800 overflow-hidden">
              <div class="h-full rounded-full ${p.barColor} transition-all duration-500" style="width: ${Math.max(p.percent, p.count > 0 ? 3 : 0)}%"></div>
            </div>
          </div>
        `
        )
        .join('');

      const contributorsHtml = data.topContributors
        .map(
          (c) => `
          <a
            href="${c.profileUrl}"
            target="_blank"
            rel="noopener noreferrer"
            class="flex items-center justify-between gap-2 p-2 rounded-lg bg-slate-950/60 hover:bg-slate-800/70 border border-slate-800/80 transition-colors"
          >
            <div class="flex items-center gap-2 min-w-0">
              <img src="${c.avatar}" alt="${escapeHtml(c.login)}" class="w-6 h-6 rounded-full border border-slate-700 shrink-0" />
              <span class="text-xs font-medium text-slate-200 truncate">${escapeHtml(c.login)}</span>
            </div>
            <span class="text-[11px] font-mono px-1.5 py-0.5 rounded bg-slate-800 text-slate-300 shrink-0">${c.count}</span>
          </a>
        `
        )
        .join('');

      const analyticsHtml = `
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
          <!-- Priority Breakdown -->
          <div class="lg:col-span-2 rounded-xl bg-slate-950/60 border border-slate-800/90 p-4 space-y-3.5">
            <div class="flex items-center justify-between">
              <h3 class="text-xs uppercase tracking-wider font-semibold text-slate-300">Where Development is Prioritized</h3>
              <span class="text-[11px] text-slate-500 font-mono">${data.totalClassified} recent commits &amp; PRs</span>
            </div>

            <!-- Current Focus Summary Callout -->
            <div class="rounded-lg ${theme.focusBg} border ${theme.focusBorder} px-3.5 py-2.5 text-xs text-slate-200 leading-relaxed">
              <span class="font-semibold ${theme.accentText}">Current Focus:</span>
              Recent activity is led by <span class="font-semibold text-white">${top1 ? top1.label : 'N/A'}</span> (${top1 ? top1.percent : 0}%)
              and <span class="font-semibold text-white">${top2 ? top2.label : 'N/A'}</span> (${top2 ? top2.percent : 0}%),
              accounting for <span class="font-mono font-semibold text-white">${combinedPct}%</span> of active work.
            </div>

            <!-- Horizontal Progress Bars -->
            <div class="space-y-2.5 pt-1">
              ${priorityBarsHtml}
            </div>
          </div>

          <!-- Top Active Contributors -->
          <div class="rounded-xl bg-slate-950/60 border border-slate-800/90 p-4 flex flex-col justify-between space-y-3">
            <div>
              <h3 class="text-xs uppercase tracking-wider font-semibold text-slate-300 mb-3">Top Active Contributors</h3>
              <div class="space-y-2">
                ${contributorsHtml || '<p class="text-xs text-slate-500">No recent commits found.</p>'}
              </div>
            </div>
            <p class="text-[11px] text-slate-500 pt-2 border-t border-slate-800/60">
              Based on the latest ${data.commits.length} commits on default branch.
            </p>
          </div>
        </div>
      `;

      // 3. Tabbed Live Feed (Commits | Open Pull Requests | Releases)
      const q = ecoState.searchQuery.trim().toLowerCase();
      let feedItemsHtml = '';

      if (ecoState.activeTab === 'commits') {
        const filtered = data.commits.filter(
          (c) =>
            !q ||
            c.message.toLowerCase().includes(q) ||
            c.authorName.toLowerCase().includes(q) ||
            c.category.label.toLowerCase().includes(q) ||
            c.shortSha.toLowerCase().includes(q)
        );
        feedItemsHtml = filtered.length
          ? filtered
              .map(
                (c) => `
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 p-3 rounded-xl bg-slate-950/60 hover:bg-slate-950 border border-slate-800/80 transition-colors">
                  <div class="min-w-0 flex-1 space-y-1">
                    <div class="flex items-start gap-2">
                      <a href="${c.url}" target="_blank" rel="noopener noreferrer" class="text-xs sm:text-sm font-medium text-slate-100 hover:text-cyan-300 transition-colors line-clamp-1">
                        ${escapeHtml(c.message)}
                      </a>
                    </div>
                    <div class="flex flex-wrap items-center gap-2 text-[11px] text-slate-400">
                      <a href="${c.authorUrl}" target="_blank" rel="noopener noreferrer" class="flex items-center gap-1.5 hover:text-slate-200">
                        <img src="${c.authorAvatar}" alt="${escapeHtml(c.authorName)}" class="w-4 h-4 rounded-full border border-slate-700" />
                        <span>${escapeHtml(c.authorName)}</span>
                      </a>
                      <span class="text-slate-600">•</span>
                      <span>${timeAgo(c.date)}</span>
                      <span class="px-2 py-0.5 rounded-full text-[10px] font-medium border ${c.category.color}">${c.category.label}</span>
                    </div>
                  </div>
                  <a href="${c.url}" target="_blank" rel="noopener noreferrer" class="self-start sm:self-center font-mono text-xs px-2 py-1 rounded-lg bg-slate-900 hover:bg-slate-800 border border-slate-700/80 text-slate-300 shrink-0">
                    ${c.shortSha}
                  </a>
                </div>
              `
              )
              .join('')
          : `<p class="text-xs text-slate-500 text-center py-8">No commits match "${escapeHtml(ecoState.searchQuery)}".</p>`;
      } else if (ecoState.activeTab === 'prs') {
        const filtered = data.prs.filter(
          (pr) =>
            !q ||
            pr.title.toLowerCase().includes(q) ||
            pr.authorName.toLowerCase().includes(q) ||
            String(pr.number).includes(q) ||
            pr.labels.some((l) => l.name.toLowerCase().includes(q))
        );
        feedItemsHtml = filtered.length
          ? filtered
              .map(
                (pr) => `
                <div class="p-3 rounded-xl bg-slate-950/60 hover:bg-slate-950 border border-slate-800/80 transition-colors space-y-1.5">
                  <div class="flex items-start justify-between gap-2">
                    <a href="${pr.url}" target="_blank" rel="noopener noreferrer" class="text-xs sm:text-sm font-medium text-slate-100 hover:text-cyan-300 transition-colors">
                      <span class="font-mono text-slate-500 mr-1">#${pr.number}</span>${escapeHtml(pr.title)}
                    </a>
                    ${
                      pr.draft
                        ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-semibold bg-slate-800 text-slate-400 border border-slate-700 shrink-0">Draft</span>'
                        : ''
                    }
                  </div>
                  <div class="flex flex-wrap items-center gap-1.5 text-[11px] text-slate-400">
                    <a href="${pr.authorUrl}" target="_blank" rel="noopener noreferrer" class="flex items-center gap-1.5 hover:text-slate-200">
                      ${pr.authorAvatar ? `<img src="${pr.authorAvatar}" alt="${escapeHtml(pr.authorName)}" class="w-4 h-4 rounded-full border border-slate-700" />` : ''}
                      <span>${escapeHtml(pr.authorName)}</span>
                    </a>
                    <span class="text-slate-600">•</span>
                    <span>updated ${timeAgo(pr.updatedAt)}</span>
                    <span class="px-2 py-0.5 rounded-full text-[10px] font-medium border ${pr.category.color}">${pr.category.label}</span>
                    ${pr.labels
                      .slice(0, 4)
                      .map(
                        (l) =>
                          `<span class="px-2 py-0.5 rounded-full text-[10px] font-medium border" style="background-color:#${l.color}22; border-color:#${l.color}55; color:#e2e8f0;">${escapeHtml(l.name)}</span>`
                      )
                      .join('')}
                  </div>
                </div>
              `
              )
              .join('')
          : `<p class="text-xs text-slate-500 text-center py-8">No open pull requests found.</p>`;
      } else {
        // Releases tab
        feedItemsHtml = data.releases.length
          ? data.releases
              .map(
                (rel) => `
                <div class="p-3.5 rounded-xl bg-slate-950/60 hover:bg-slate-950 border border-slate-800/80 transition-colors space-y-1.5">
                  <div class="flex items-center justify-between gap-2">
                    <div class="flex items-center gap-2 min-w-0">
                      <a href="${rel.html_url}" target="_blank" rel="noopener noreferrer" class="font-mono text-xs sm:text-sm font-bold ${theme.accentText} hover:underline truncate">
                        ${escapeHtml(rel.tag_name)}
                      </a>
                      ${
                        rel.name && rel.name !== rel.tag_name
                          ? `<span class="text-xs text-slate-300 font-medium truncate">${escapeHtml(rel.name)}</span>`
                          : ''
                      }
                      ${
                        rel.prerelease
                          ? '<span class="px-1.5 py-0.5 rounded text-[10px] font-medium bg-amber-500/15 text-amber-300 border border-amber-500/30">Pre-release</span>'
                          : ''
                      }
                    </div>
                    <span class="text-[11px] font-mono text-slate-500 shrink-0">${formatDate(rel.published_at)}</span>
                  </div>
                  <p class="text-xs text-slate-400 leading-relaxed">${escapeHtml(truncateText(rel.body, 220))}</p>
                </div>
              `
              )
              .join('')
          : `<p class="text-xs text-slate-500 text-center py-8">No published GitHub releases for this repository.</p>`;
      }

      const tabBtnClass = (tab) =>
        ecoState.activeTab === tab
          ? `${theme.tabActive} border`
          : 'text-slate-400 hover:text-slate-200 border border-transparent';

      const feedHtml = `
        <div class="space-y-3">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
            <!-- Tabs -->
            <div class="flex items-center gap-1.5 bg-slate-950/80 p-1 rounded-xl border border-slate-800 self-start">
              <button data-eco="${ecoId}" data-tab="commits" class="feed-tab px-3 py-1.5 rounded-lg text-xs font-medium transition-colors ${tabBtnClass('commits')}">
                Commits <span class="font-mono opacity-75 ml-0.5">(${data.commits.length})</span>
              </button>
              <button data-eco="${ecoId}" data-tab="prs" class="feed-tab px-3 py-1.5 rounded-lg text-xs font-medium transition-colors ${tabBtnClass('prs')}">
                Open PRs <span class="font-mono opacity-75 ml-0.5">(${data.prs.length})</span>
              </button>
              <button data-eco="${ecoId}" data-tab="releases" class="feed-tab px-3 py-1.5 rounded-lg text-xs font-medium transition-colors ${tabBtnClass('releases')}">
                Releases <span class="font-mono opacity-75 ml-0.5">(${data.releases.length})</span>
              </button>
            </div>

            <!-- Search Input (shown for Commits & PRs) -->
            ${
              ecoState.activeTab !== 'releases'
                ? `
                <div class="relative w-full sm:w-64">
                  <svg class="w-3.5 h-3.5 text-slate-500 absolute left-3 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                  </svg>
                  <input
                    type="text"
                    data-eco="${ecoId}"
                    value="${escapeHtml(ecoState.searchQuery)}"
                    placeholder="Filter ${ecoState.activeTab === 'commits' ? 'commits, authors, areas' : 'PRs, labels, authors'}..."
                    class="feed-search w-full pl-8 pr-3 py-1.5 rounded-lg bg-slate-950 border border-slate-800 focus:border-cyan-500 text-xs text-slate-200 placeholder-slate-500 focus:outline-none"
                  />
                </div>
              `
                : ''
            }
          </div>

          <!-- Feed List -->
          <div class="space-y-2 max-h-[520px] overflow-y-auto pr-1">
            ${feedItemsHtml}
          </div>
        </div>
      `;

      return `
        <section class="rounded-2xl bg-slate-900/90 border border-slate-800 p-4 sm:p-5 space-y-5 shadow-xl shadow-black/20">
          ${headerHtml}
          ${kpiHtml}
          ${analyticsHtml}
          ${feedHtml}
        </section>
      `;
    }

    function renderDashboard() {
      updateModeButtons();
      const grid = document.getElementById('dashboardGrid');

      if (state.mode === 'compare') {
        grid.className = 'grid grid-cols-1 xl:grid-cols-2 gap-6';
        grid.innerHTML = renderEcosystemPanel('gno') + renderEcosystemPanel('atomone');
      } else {
        grid.className = 'grid grid-cols-1 gap-6';
        grid.innerHTML = renderEcosystemPanel(state.mode);
      }

      bindDynamicEvents();
    }

    // =========================================================================
    // 6. EVENT LISTENERS
    // =========================================================================
    function bindDynamicEvents() {
      // Repo selectors
      document.querySelectorAll('.repo-select').forEach((sel) => {
        sel.addEventListener('change', (e) => {
          const ecoId = e.target.dataset.eco;
          state.ecosystems[ecoId].selectedRepo = e.target.value;
          state.ecosystems[ecoId].data = null;
          fetchEcosystemData(ecoId);
        });
      });

      // Feed tabs
      document.querySelectorAll('.feed-tab').forEach((btn) => {
        btn.addEventListener('click', (e) => {
          const ecoId = e.currentTarget.dataset.eco;
          state.ecosystems[ecoId].activeTab = e.currentTarget.dataset.tab;
          renderDashboard();
        });
      });

      // Search inputs
      document.querySelectorAll('.feed-search').forEach((input) => {
        input.addEventListener('input', (e) => {
          const ecoId = e.target.dataset.eco;
          const cursorPos = e.target.selectionStart;
          state.ecosystems[ecoId].searchQuery = e.target.value;
          renderDashboard();
          // Restore focus and cursor position after re-render
          const newInput = document.querySelector(`.feed-search[data-eco="${ecoId}"]`);
          if (newInput) {
            newInput.focus();
            newInput.setSelectionRange(cursorPos, cursorPos);
          }
        });
      });
    }

    function initStaticEvents() {
      // View mode switcher
      document.querySelectorAll('.mode-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          const newMode = btn.dataset.mode;
          if (state.mode === newMode) return;
          state.mode = newMode;
          renderDashboard();

          // Fetch if target ecosystem hasn't been loaded yet
          const targets = newMode === 'compare' ? ['gno', 'atomone'] : [newMode];
          targets.forEach((id) => {
            if (!state.ecosystems[id].data && !state.ecosystems[id].loading) {
              fetchEcosystemData(id);
            }
          });
        });
      });

      // Refresh button
      document.getElementById('refreshBtn').addEventListener('click', refreshActiveEcosystems);

      // Token drawer toggle
      const tokenDrawer = document.getElementById('tokenDrawer');
      const tokenInput = document.getElementById('ghTokenInput');
      const tokenBtnLabel = document.getElementById('tokenBtnLabel');

      if (state.token) {
        tokenInput.value = state.token;
        tokenBtnLabel.textContent = 'Token Active';
      }

      document.getElementById('toggleTokenBtn').addEventListener('click', () => {
        tokenDrawer.classList.toggle('hidden');
      });

      document.getElementById('openTokenFromBanner').addEventListener('click', () => {
        tokenDrawer.classList.remove('hidden');
        tokenInput.focus();
      });

      document.getElementById('saveTokenBtn').addEventListener('click', () => {
        const val = tokenInput.value.trim();
        state.token = val;
        if (val) {
          localStorage.setItem('gh_progress_tracker_token', val);
          tokenBtnLabel.textContent = 'Token Active';
        } else {
          localStorage.removeItem('gh_progress_tracker_token');
          tokenBtnLabel.textContent = 'GitHub Token';
        }
        tokenDrawer.classList.add('hidden');
        refreshActiveEcosystems();
      });

      document.getElementById('clearTokenBtn').addEventListener('click', () => {
        state.token = '';
        tokenInput.value = '';
        localStorage.removeItem('gh_progress_tracker_token');
        tokenBtnLabel.textContent = 'GitHub Token';
        tokenDrawer.classList.add('hidden');
        refreshActiveEcosystems();
      });
    }

    // Initialize on load
    window.addEventListener('DOMContentLoaded', () => {
      initStaticEvents();
      renderDashboard();
      fetchEcosystemData('gno');
    });
  </script>
</body>
</html>
