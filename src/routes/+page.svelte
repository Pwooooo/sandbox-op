<script lang="ts">
  import { Play, RotateCcw, Download, TrendingDown, BarChart3, FileText, DollarSign } from 'lucide-svelte';

  type AssetTab = 'stock' | 'bookings' | 'sec10q' | 'devex';
  let activeTab: AssetTab = $state('stock');
  let animKey = $state(0);

  const stockPts = [
    [0, 95], [4, 98], [8, 84], [14, 81], [18, 87], [24, 65],
    [28, 70], [34, 57], [40, 61], [44, 46], [49, 42], [55, 48],
    [61, 57], [67, 49], [70, 36], [76, 40], [83, 51], [89, 54],
    [92, 43], [96, 46], [100, 57]
  ];

  const bookings = [
    { q: '1Q24', val: 924, pct: 19, drop: false },
    { q: '2Q24', val: 955, pct: 22, drop: false },
    { q: '3Q24', val: 1129, pct: 34, drop: false },
    { q: '4Q24', val: 1362, pct: 21, drop: false },
    { q: '1Q25', val: 1207, pct: 31, drop: false },
    { q: '2Q25', val: 1438, pct: 51, drop: false },
    { q: '3Q25', val: 1922, pct: 70, drop: false },
    { q: '4Q25', val: 2222, pct: 63, drop: false },
    { q: '1Q26', val: 1731, pct: 43, drop: true }
  ];

  function stockSvgPath() {
    return stockPts
      .map(([x, v], i) => {
        const px = 80 + (x / 100) * 1160;
        const py = 460 - ((v - 30) / 75) * 320;
        return `${i === 0 ? 'M' : 'L'} ${px.toFixed(1)} ${py.toFixed(1)}`;
      })
      .join(' ');
  }

  function bookingsLinePath() {
    const pts = bookings.map((b, i) => [110 + i * 138, 470 - (b.pct / 85) * 300]);
    let d = `M ${pts[0][0]} ${pts[0][1].toFixed(1)}`;
    for (let i = 0; i < pts.length - 1; i++) {
      const [x0, y0] = pts[Math.max(0, i - 1)];
      const [x1, y1] = pts[i];
      const [x2, y2] = pts[i + 1];
      const [x3, y3] = pts[Math.min(pts.length - 1, i + 2)];
      const cp1x = x1 + (x2 - x0) / 6;
      const cp1y = y1 + (y2 - y0) / 6;
      const cp2x = x2 - (x3 - x1) / 6;
      const cp2y = y2 - (y3 - y1) / 6;
      d += ` C ${cp1x.toFixed(1)} ${cp1y.toFixed(1)}, ${cp2x.toFixed(1)} ${cp2y.toFixed(1)}, ${x2.toFixed(1)} ${y2.toFixed(1)}`;
    }
    return d;
  }

  function replay() {
    animKey += 1;
  }

  function exportSvgPng() {
    const svg = document.getElementById('asset-svg') as SVGSVGElement | null;
    if (!svg) return;
    const serializer = new XMLSerializer();
    const svgStr = serializer.serializeToString(svg);
    const blob = new Blob([svgStr], { type: 'image/svg+xml;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const img = new Image();
    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = 1440;
      canvas.height = 760;
      const ctx = canvas.getContext('2d');
      if (ctx) {
        ctx.drawImage(img, 0, 0, 1440, 760);
        const a = document.createElement('a');
        a.download = `${activeTab}_asset.png`;
        a.href = canvas.toDataURL('image/png');
        a.click();
      }
      URL.revokeObjectURL(url);
    };
    img.src = url;
  }
</script>

<div class="min-h-screen bg-[#09090d] text-zinc-100 flex flex-col">
  <header class="border-b border-zinc-800/80 px-6 py-4 flex items-center justify-between bg-[#0d0d14]">
    <div class="flex items-center gap-3">
      <div class="w-3 h-3 rounded-full bg-rose-500 shadow-[0_0_12px_#f43f5e]"></div>
      <h1 class="font-bold tracking-tight text-lg">Sandbox-OP <span class="text-zinc-500 font-normal">• SvelteKit Documentary Asset Studio</span></h1>
    </div>

    <div class="flex items-center gap-2">
      <button onclick={replay} class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-xs font-medium transition">
        <RotateCcw class="w-3.5 h-3.5" /> Replay Animation
      </button>
      <button onclick={exportSvgPng} class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-rose-500 hover:bg-rose-400 text-black text-xs font-bold transition">
        <Download class="w-3.5 h-3.5" /> Export PNG
      </button>
    </div>
  </header>

  <main class="flex-1 max-w-6xl w-full mx-auto p-6 flex flex-col gap-6">
    <!-- Asset Tabs -->
    <div class="grid grid-cols-4 gap-3">
      <button onclick={() => { activeTab = 'stock'; replay(); }} class="flex items-center gap-2.5 p-3 rounded-xl border text-left transition {activeTab === 'stock' ? 'bg-zinc-900 border-rose-500/50 text-white' : 'bg-zinc-950/60 border-zinc-800/80 text-zinc-400 hover:text-zinc-200'}">
        <TrendingDown class="w-4 h-4 text-rose-400 shrink-0" />
        <div>
          <div class="text-xs font-bold">RBLX Stock Chart</div>
          <div class="text-[11px] text-zinc-500">-39.62% Animated Curve</div>
        </div>
      </button>

      <button onclick={() => { activeTab = 'bookings'; replay(); }} class="flex items-center gap-2.5 p-3 rounded-xl border text-left transition {activeTab === 'bookings' ? 'bg-zinc-900 border-blue-500/50 text-white' : 'bg-zinc-950/60 border-zinc-800/80 text-zinc-400 hover:text-zinc-200'}">
        <BarChart3 class="w-4 h-4 text-blue-400 shrink-0" />
        <div>
          <div class="text-xs font-bold">Bookings Growth</div>
          <div class="text-[11px] text-zinc-500">1Q24 → 1Q26 Drop</div>
        </div>
      </button>

      <button onclick={() => { activeTab = 'sec10q'; replay(); }} class="flex items-center gap-2.5 p-3 rounded-xl border text-left transition {activeTab === 'sec10q' ? 'bg-zinc-900 border-emerald-500/50 text-white' : 'bg-zinc-950/60 border-zinc-800/80 text-zinc-400 hover:text-zinc-200'}">
        <FileText class="w-4 h-4 text-emerald-400 shrink-0" />
        <div>
          <div class="text-xs font-bold">SEC Form 10-Q</div>
          <div class="text-[11px] text-zinc-500">138M DAUs • 1.8M Paying</div>
        </div>
      </button>

      <button onclick={() => { activeTab = 'devex'; replay(); }} class="flex items-center gap-2.5 p-3 rounded-xl border text-left transition {activeTab === 'devex' ? 'bg-zinc-900 border-amber-500/50 text-white' : 'bg-zinc-950/60 border-zinc-800/80 text-zinc-400 hover:text-zinc-200'}">
        <DollarSign class="w-4 h-4 text-amber-400 shrink-0" />
        <div>
          <div class="text-xs font-bold">DevEx Card</div>
          <div class="text-[11px] text-zinc-500">30,000 R$ = $105 USD</div>
        </div>
      </button>
    </div>

    <!-- Stage -->
    <div class="rounded-2xl border border-zinc-800/80 bg-[#07070a] p-6 shadow-2xl flex items-center justify-center">
      {#key animKey}
        {#if activeTab === 'stock'}
          <svg id="asset-svg" viewBox="0 0 1320 560" class="w-full max-w-5xl rounded-2xl">
            <defs>
              <linearGradient id="stockFill" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#ef4444" stop-opacity="0.30" />
                <stop offset="100%" stop-color="#ef4444" stop-opacity="0" />
              </linearGradient>
            </defs>
            <rect x="0" y="0" width="1320" height="560" rx="24" fill="#0d0d0f" />
            <text x="56" y="54" fill="#a1a1aa" font-size="22" font-weight="700" font-family="Inter, sans-serif">Roblox Corporation • NYSE: RBLX</text>
            <text x="56" y="114" fill="#ffffff" font-size="52" font-weight="800" font-family="Inter, sans-serif">$57.38</text>
            <text x="266" y="110" fill="#ef4444" font-size="26" font-weight="700" font-family="Inter, sans-serif">USD  -37.65 (-39.62%) ↓</text>
            {#each [100, 80, 60, 40] as val}
              {@const y = 460 - ((val - 30) / 75) * 320}
              <line x1="80" y1={y} x2="1240" y2={y} stroke="#1f1f23" stroke-width="1.5" stroke-dasharray="6 6" />
              <text x="64" y={y + 5} fill="#71717a" font-size="16" text-anchor="end" font-family="monospace">{val}</text>
            {/each}
            {#each ['Dec', 'Feb', 'Apr', 'Jun', 'Aug', 'Oct'] as m, i}
              <text x={80 + (i / 5) * 1160} y="498" fill="#a1a1aa" font-size="18" text-anchor="middle" font-family="Inter, sans-serif">{m}</text>
            {/each}
            <path d="{stockSvgPath()} L 1240 460 L 80 460 Z" fill="url(#stockFill)" />
            <path d={stockSvgPath()} fill="none" stroke="#ef4444" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" class="animate-draw-line" />
            <circle cx="1240" cy="344.8" r="8" fill="#ef4444" stroke="#ffffff" stroke-width="2.5" />
          </svg>
        {:else if activeTab === 'bookings'}
          <svg id="asset-svg" viewBox="0 0 1320 560" class="w-full max-w-5xl rounded-2xl">
            <defs>
              <filter id="lineGlow" x="-10%" y="-20%" width="120%" height="140%">
                <feDropShadow dx="0" dy="2" stdDeviation="4" flood-color="#ffffff" flood-opacity="0.35" />
              </filter>
            </defs>
            <rect x="0" y="0" width="1320" height="560" rx="24" fill="#0d0d0f" />
            <text x="56" y="54" fill="#ffffff" font-size="34" font-weight="800" font-family="Inter, sans-serif">Roblox Bookings ($ in millions)</text>
            <text x="56" y="88" fill="#a1a1aa" font-size="18" font-family="Inter, sans-serif">2026 Outlook Cut • Q1 2026 Growth Slowdown</text>
            {#each bookings as b, i}
              {@const bx = 76 + i * 138}
              {@const bh = (b.val / 2400) * 310}
              {@const by = 470 - bh}
              <rect x={bx} y={by} width="68" height={bh} rx="10" fill={b.drop ? '#ef4444' : '#3b82f6'} style="animation-delay: {i * 70}ms" class="animate-bar" />
              <text x={bx + 34} y={by - 14} fill={b.drop ? '#fca5a5' : '#e4e4e7'} font-size="17" font-weight="700" text-anchor="middle" font-family="Inter, sans-serif">${b.val.toLocaleString()}</text>
              <text x={bx + 34} y="502" fill={b.drop ? '#f87171' : '#a1a1aa'} font-size="17" font-weight="700" text-anchor="middle" font-family="Inter, sans-serif">{b.q}</text>
            {/each}
            <path d={bookingsLinePath()} fill="none" stroke="#ffffff" stroke-width="6" stroke-linecap="round" stroke-linejoin="round" filter="url(#lineGlow)" class="animate-draw-line" />
          </svg>
        {:else if activeTab === 'sec10q'}
          <svg id="asset-svg" viewBox="0 0 1320 560" class="w-full max-w-5xl rounded-2xl">
            <rect x="0" y="0" width="1320" height="560" rx="24" fill="#0d0d0f" />
            <text x="56" y="58" fill="#f4f4f5" font-size="24" font-weight="800" font-family="Inter, sans-serif">ROBLOX CORPORATION</text>
            <text x="1264" y="58" fill="#a1a1aa" font-size="20" text-anchor="end" font-family="Inter, sans-serif">Q3 2026 • SEC Form 10-Q</text>
            <text x="56" y="176" fill="#ffffff" font-size="76" font-weight="800" font-family="Inter, sans-serif">138M</text>
            <text x="56" y="212" fill="#a1a1aa" font-size="22" font-family="Inter, sans-serif">Average Daily Active Users (DAUs)</text>
            <text x="56" y="336" fill="#f87171" font-size="64" font-weight="800" font-family="Inter, sans-serif">1.8M</text>
            <text x="56" y="370" fill="#d4d4d8" font-size="20" font-family="Inter, sans-serif">Daily Paying Users • Q3 2026</text>
            <text x="680" y="336" fill="#ffffff" font-size="64" font-weight="800" font-family="Inter, sans-serif">2.3M</text>
            <text x="680" y="370" fill="#a1a1aa" font-size="20" font-family="Inter, sans-serif">Daily Paying Users • Q3 2025</text>
            <text x="56" y="486" fill="#4ade80" font-size="56" font-weight="800" font-family="Inter, sans-serif">+16% YoY</text>
            <text x="56" y="520" fill="#d4d4d8" font-size="22" font-family="Inter, sans-serif">Revenue Growth ($1.572B vs. $1.360B)</text>
          </svg>
        {:else}
          <svg id="asset-svg" viewBox="0 0 1320 460" class="w-full max-w-5xl rounded-2xl">
            <rect x="0" y="0" width="1320" height="460" rx="24" fill="#0d0d0f" />
            <text x="56" y="68" fill="#ffffff" font-size="38" font-weight="800" font-family="Inter, sans-serif">Developer Exchange (DevEx)</text>
            <rect x="56" y="106" width="1208" height="148" rx="16" fill="#17171a" />
            <text x="90" y="148" fill="#a1a1aa" font-size="20" font-family="Inter, sans-serif">Money is waiting for you!</text>
            <text x="90" y="216" fill="#ffffff" font-size="48" font-weight="800" font-family="Inter, sans-serif">R$ 158,431</text>
            <rect x="1030" y="148" width="200" height="64" rx="12" fill="#0ea5e9" />
            <text x="1130" y="188" fill="#ffffff" font-size="22" font-weight="800" text-anchor="middle" font-family="Inter, sans-serif">CASH OUT</text>
            <rect x="48" y="294" width="845" height="46" rx="8" fill="#facc15" fill-opacity="0.28" class="animate-sweep" />
            <text x="56" y="326" fill="#facc15" font-size="28" font-weight="800" font-family="Inter, sans-serif">Current Exchange Rate: 30,000 Robux = $105.00 USD</text>
            <text x="56" y="382" fill="#a1a1aa" font-size="22" font-family="Inter, sans-serif">Turn community-built Roblox experiences into real-world payouts.</text>
          </svg>
        {/if}
      {/key}
    </div>
  </main>
</div>
