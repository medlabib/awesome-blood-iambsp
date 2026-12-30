# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Projects built with Blood, the systems language from Anomaly, and tools built for it. Every entry was checked against its own repository: its file tree read, its Blood source counted where it has any, its build instructions read, and its link fetched.

Blood is a language for building anything fast: typed effects, memory safety with no garbage collector, built-in verification, and a native UI library. It is early pre-alpha, and people have built an unusual amount with it in a short time.

Three claims are kept apart on purpose here, because they are not the same thing:

- **Written in Blood** means the program itself is Blood code.
- **Built for Blood** means a tool that works on Blood code without being written in it. Those are listed in [Tooling built for Blood](#tooling-built-for-blood), and say what they are written in.
- **A port, rewrite or wrapper** says so in its description. Plenty of projects are a Blood engine with a thin harness in another language.

## Contents

- [What belongs here](#what-belongs-here)
- [The language and toolchain](#the-language-and-toolchain)
- [Tooling built for Blood](#tooling-built-for-blood)
- [Browsers and rendering](#browsers-and-rendering)
- [UI and app frameworks](#ui-and-app-frameworks)
- [Desktop apps](#desktop-apps)
- [Data and storage](#data-and-storage)
- [Media](#media)
- [Developer tools and agents](#developer-tools-and-agents)
- [Testing, security and verification](#testing-security-and-verification)
- [Games and graphics](#games-and-graphics)
- [Machine learning](#machine-learning)
- [Systems, hardware and embedded](#systems-hardware-and-embedded)
- [Learning](#learning)
- [How this list stays current](#how-this-list-stays-current)
- [Contributors](#contributors)

## What belongs here

- The project exists in public and its link resolves.
- It is one of two kinds of thing, and the entry says which:
  - **Written in Blood**: the program itself is Blood code. Its repository contains `.blood` source, and a repository with no `.blood` file in it is not a Blood program, however it describes itself. GitHub's language label proves nothing either way. These fill the sections from [Browsers and rendering](#browsers-and-rendering) down.
  - **Built for Blood**: a tool that works on Blood code without being written in it, such as a planner, verifier, generator, editor or agent. These go in [Tooling built for Blood](#tooling-built-for-blood), and the entry says what the tool is written in. None of them is described as a Blood program.
- A program may be a Blood engine under a thin harness in another language. That still counts as written in Blood, and the description says so when the Blood part is small.
- One line per entry, saying what the project does. No marketing, no badges, no stars in the description.
- Entries are alphabetical inside a section, and a project appears once.
- A project that is archived, deleted, or has not been touched in a year comes off the list. If it is still worth reading, it is kept and marked archived.

## The language and toolchain

- [Blood](https://github.com/anomalyco/blood) - The language and its compiler, from the team behind OpenCode.
- [blood-anything](https://github.com/nazeeh111/blood-anything) - Moves an app to Blood one function at a time, with differential tests and benchmarks at each step.
- [blood-benchmarks](https://github.com/anomalyco/blood-benchmarks) - Reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, with zero unsafe code.
- [blood-nix](https://github.com/grisetio/blood-nix) - Nix packages, modules, templates and a hermetic builder for Blood.
- [blood-textmate](https://github.com/anomalyco/blood-textmate) - TextMate grammar, for editors that use one.
- [blood-web](https://github.com/anomalyco/blood-web) - The official web framework: static and server rendering, streaming, islands, live updates and single-page mode.
- [bpack](https://github.com/anomalyco/bpack) - Builds Linux OCI images from Dockerfiles, without Docker, BuildKit or a daemon.
- [casket](https://github.com/anomalyco/casket) - Native build isolation for Linux and macOS.
- [paint2blood](https://github.com/haalp/paint2blood) - Ports Python, Go, TypeScript and Rust to Blood, checking every function against the original.
- [thorn](https://github.com/anomalyco/thorn) - The package manager and build system, with recipes written in JavaScript.
- [tree-sitter-blood](https://github.com/anomalyco/tree-sitter-blood) - Tree-sitter grammar for Blood, generated from the official parser.

## Tooling built for Blood

Tools that work on Blood code without being written in it. Each entry says what the tool is written in; none of these is a Blood program.

- [blood-anything (medlabib)](https://github.com/medlabib/bloodanything) - Incremental migration harness that ports Python, TypeScript, JavaScript, and Go code to Blood via C ABI or WebAssembly bridges, with effect replay, fuzzing, a five-stage verifier, and an MCP 2.0 server; written in Rust.
- [blood-builder](https://github.com/sumeetingenuity/blood-builder) - Plans a Blood app on a visual canvas, checks its types, effects and state machines before generating Blood 0.0.26 source, and offers the same operations to agents over MCP; written in Node.js with no dependencies.

## Browsers and rendering

- [Bless](https://github.com/ryuzcorp/bless) - A JavaScript engine and runtime in pure Blood.
- [Blood Browser](https://github.com/context-dot-dev/blood-browser) - A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, Puppeteer, Selenium and MCP in one file.
- [Blu](https://github.com/cortesi/blu) - An embeddable Luau runtime with a type checker, bytecode compiler, VM and WebAssembly playground.
- [Cyclops](https://github.com/jimnguyendev/cyclops) - A headless browser for agents where V8 runs the page scripts and everything around it is Blood.
- [Hemoglobin](https://github.com/G-man3207/Hemoglobin) - A browser built from scratch for humans and agents, with no Chromium, WebKit or Gecko inside. Linux first.
- [Raiton](https://github.com/croissantsam/raiton) - A web engine written entirely in Blood, early in development.
- [v8-blood](https://github.com/yvescomputer/v8-blood) - V8 rewritten in Blood: an interpreter, an optimising compiler and native regular expressions.

## UI and app frameworks

- [blood-native](https://github.com/erkamyaman/blood-native) - Native iOS and Android apps in Blood through Expo, benchmarked at up to 13× faster than React Native.
- [blood-oath](https://github.com/baronunread/blood-oath) - Accounts and sign-in for Blood apps, in the spirit of Better Auth.
- [Blood UI](https://github.com/withden/blood-ui) - Free UI components you copy into a project or hand to a coding agent.
- [bloodcn](https://github.com/dazacode/bloodcn) - Components in the shadcn/ui style for Blood: 61 accessible pieces, 8 themes and headless tests.
- [BloodHeroUI](https://github.com/Porabuild/BloodHeroUI) - The HeroUI v3 design system, built on Blood.
- [BloodUI](https://github.com/Mail-0/BloodUI) - GPUI replicated in Blood, aiming at full parity with the Rust original.
- [bone-native](https://github.com/tuancookiez-hub/bone-native) - iPhone and Android apps in pure Blood, with no Swift, Java, Kotlin or JavaScript files.
- [Ferrocrit](https://github.com/ssraavi/Ferrocrit) - A web framework with typed routes, validation, OpenAPI 3.1 and a Django-style ORM.
- [hemocharts](https://github.com/fcaravaca/hemocharts) - Charting with a zero-dependency core: 35 chart types, SVG and WebAssembly.
- [hyper-blood](https://github.com/tunnckoCoreHQ/hyper-blood) - One API definition that generates the server, OpenAPI, an MCP server, auth, a CLI and typed clients.
- [oxy](https://github.com/mysbryce/oxy) - A lightweight cross-platform desktop framework.
- [serumui](https://github.com/rishabhx29/serumui) - A copy-paste component library and registry.
- [vein](https://github.com/atresnjo/vein) - Real UIKit and AppKit views from Blood code, in the spirit of React Native.
- [venule](https://github.com/samar-58/venule) - One Blood codebase for iPhone and Android.
- [vessel](https://github.com/handotdev/vessel) - A React framework whose native server is written in Blood; the framework itself, and most of the repository, is JavaScript.
- [youngblood](https://github.com/withyoungblood/youngblood) - The backend, the native apps, the API and an MCP agent framework in one.

## Desktop apps

- [Aorta](https://github.com/aarushvan/Aorta) - A native code editor for Windows and Apple silicon with VS Code shortcuts and themes, without Electron.
- [batuin](https://github.com/minpeter/batuin) - A clean-room, Atuin-compatible shell history CLI and sync client, with a fuzzy terminal UI.
- [bld](https://github.com/suwupnil/bld) - A minimal macOS archiver with a Metal treemap, benchmarked at 3.3× faster than Keka.
- [blood-messages](https://github.com/peterpme/blood-messages) - The iMessage app rebuilt in Blood.
- [Blood Office](https://github.com/saboorsarem/Blood-Office) - Writer, Calc and Slides on a GPU-accelerated UI, reading and writing DOCX, XLSX, PPTX and PDF.
- [Blood Trail](https://github.com/YAN-XBT/bloodtrail) - A CCleaner alternative for Windows and Mac that also shows what each app is doing: memory and CPU, the servers it contacts, mic and camera use, junk and startup items. It finds junk but does not delete it yet.
- [Bloodcast](https://github.com/alexeira/bloodcast) - A screen recorder for macOS and Windows that moves the camera for you.
- [Bloodcast Launcher](https://github.com/ChloeVPin/Bloodcast) - A small macOS launcher with native Liquid Glass.
- [blooddesk](https://github.com/Dafenxz0/blooddesk) - A remote desktop in the AnyDesk and RustDesk mould: a 1.2 MB binary with one server for both roles.
- [bloodfetch](https://github.com/mortezaom/bloodfetch) - A neofetch-style system information tool for Windows, Linux and macOS.
- [bloodify](https://github.com/awesamarth/bloodify) - Spotify rebuilt from scratch as a 7 MB native player for the Mac. Unofficial.
- [Bloodnote](https://github.com/ahmed-dev25/bloodnote) - Obsidian-compatible Markdown notes for Windows in a 3.34 MB installer, with no Electron or WebView.
- [BloodQL](https://github.com/UrosNikolic/bloodql) - A database GUI for PostgreSQL, MySQL, SQLite and ClickHouse.
- [Bloodsidian](https://github.com/sakib3201/bloodsidian) - Opens an Obsidian vault as plain Markdown in a native window, with no conversion and no database.
- [Bloodstone](https://github.com/TPAteeq/bloodstone) - The same Obsidian vault app for the Mac: a small native port of Bloodsidian.
- [bloodstream](https://github.com/erik-kroon/bloodstream) - A native Mac player that starts a film while it is still arriving.
- [Bloodym](https://github.com/gusquadri/bloodym) - An unofficial YouTube Music client for Mac and Linux, with no Electron or web views: a 4.8 MB download, synced lyrics, a terminal player, and its own audio engine under 2,000 lines of C.
- [clot](https://github.com/isthisben/clot) - A 350 KB native macOS screen recorder with an MCP server, in Blood and Objective-C.
- [clottr](https://github.com/maria-rcks/clottr) - A small, fast screenshot tool for the Mac, with annotation and OCR.
- [coagula](https://github.com/Siyfion/coagula) - An API workbench in one native binary: curl-style CLI, GUI, TUI, load and diff testing, and an MCP server.
- [devour](https://github.com/fahmiirsyadk/devour) - Logs, traces, metrics and uptime checks in one small program.
- [Leech](https://github.com/cyriltovena/leech) - A native macOS disk explorer built with Blood and Metal, for finding large files and clearing build caches.
- [macsweep-blood](https://github.com/muthhukumar/macsweep-blood) - A small macOS disk cleaner, built as a demonstration of Blood.
- [muoi](https://github.com/louishuyng/muoi) - An open-source keyboard launcher for macOS, with clipboard history.
- [Napkin Canvas](https://github.com/rassul-red/napkin-canvas) - Shows the designs your coding agent makes on one live board, with no browser inside.
- [omarchy-blood](https://github.com/klownDEV/omarchy-blood) - Desktop health checks and system tools for Omarchy.
- [sap](https://github.com/rtzll/sap) - Git worktrees for macOS, with copy-on-write file sharing on APFS.
- [Vein](https://github.com/AidenGeunGeun/Vein) - A local transcriber for the Mac that keeps the audio on the machine.
- [Vein File Manager](https://github.com/goamaan/Vein) - A Finder replacement with a size map, saved searches and two folders side by side.
- [Vein for Windows](https://github.com/TryWorld2026/vein) - A Windows disk space visualiser, ported from Leech.

## Data and storage

- [bctx](https://github.com/saadel/bctx) - A local codebase context engine for coding agents, backed by SQLite.
- [blood-supercluster](https://github.com/y0u-0/blood-supercluster) - Supercluster rewritten in Blood, so map clusters load faster.
- [BloodDB](https://github.com/0xkernveil/BloodDB) - A single-file versioned database for local data and agent memory, with branches, three-way merge and vector search.
- [bloodgraph](https://github.com/oieduardorabelo/bloodgraph) - Durable workflows that survive a crash, in the spirit of LangGraph.
- [Bloodgres](https://github.com/bloodgres/bloodgres) - An embeddable PostgreSQL-dialect database, written from scratch, that speaks the PostgreSQL wire protocol.
- [bloodhouse](https://github.com/sdairs/bloodhouse) - A for-fun port of ClickHouse in pure Blood.
- [iceblood](https://github.com/nicosuave/iceblood) - An Iceberg-native OLAP engine that speaks the DuckDB SQL dialect.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - A MongoDB client.
- [spatter](https://github.com/rvcas/spatter) - A type-safe SQL query builder in the Drizzle style, for PostgreSQL, MySQL and SQLite.

## Media

- [Arteria](https://github.com/regueiroangel/arteria) - Motion graphics for agents: one JSON file in, one MP4 out.
- [blood-pdf](https://github.com/luisfelipeluis49/blood-pdf) - HTML and CSS to PDF without a browser, in a third of a megabyte of WebAssembly.
- [blood-stt](https://github.com/forktheseguys/blood-stt) - Five speech-to-text engines written in Blood.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - An HTML-to-video engine that renders without a browser.
- [bloodpdf](https://github.com/ilyasakin/bloodpdf) - An HTML and CSS to PDF engine in pure Blood, aiming at 1:1 parity with Chrome.
- [bloodshot](https://github.com/anomalyco/bloodshot) - A code-first film studio written in Blood.
- [bloodspatial](https://github.com/Skeegan123/bloodspatial) - Local 3D reconstruction and Gaussian splatting, with dual-fisheye support and a macOS viewer.
- [bloodtorrent](https://github.com/Illyism/bloodtorrent) - A BitTorrent client, instant video streamer and Cast player, with a Metal macOS app.
- [bloodtv](https://github.com/isbkch/bloodtv) - A free IPTV player for Apple silicon Macs and Android TV, under 5 MB.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Videos from code: SVG, captions, footage, sound, shaders and 3D. Windows first.
- [koma](https://github.com/nichochar/koma) - An agent-first photo editor for the Mac.
- [meshframe](https://github.com/tripplyons/meshframe) - An agentic video editor.
- [Murmur](https://github.com/mattmartinez/Murmur) - Background dictation for Hyprland, KDE, GNOME and X11.
- [pageblood](https://github.com/SV-stark/pageblood) - A PDF rasteriser and reader core for digital and scanned pages, with no dependencies.
- [platelet](https://github.com/corasan/platelet) - Pixel art from a small text file, with a CLI and an MCP server, for agents that need sprites.
- [retina](https://github.com/BenGFly/retina) - A GPU path tracer built for agents that make films.
- [smear](https://github.com/alecharmon/smear) - Audio and video tools in Blood behind an FFmpeg-compatible command line for macOS and Linux: trimming, container changes, audio extraction, thumbnails and encoding, with anything it cannot handle handed back to the FFmpeg you already have.

## Developer tools and agents

- [argos](https://github.com/ribelo/argos) - A headless, window-centric Wayland compositor and MCP server for agents.
- [b3code](https://github.com/maria-rcks/b3code) - T3 Code rewritten in Blood.
- [bliggity](https://github.com/Den1zzDev/bliggity) - A Blood fork of ziggity, for reviewing Git and pull requests in a terminal.
- [blood-aws](https://github.com/guizmaii-opensource/blood-aws) - An unofficial AWS SDK, generated from AWS's own Smithy models.
- [blood-code](https://github.com/decocereus/blood-code) - A custom frontend for T3 Code, compiled to WebAssembly.
- [blood-computer-use](https://github.com/robzilla1738/blood-computer-use) - An MCP server, CLI and library that let agents drive Mac apps in the background.
- [blood-mcp](https://github.com/AndreaGriffiths11/blood-mcp) - An MCP server written in Blood.
- [blood-phone](https://github.com/lusor-ai/blood-phone) - A mobile phone CLI and stdio MCP server in one 1.5 MB binary, with about a millisecond cold start.
- [blood-transfusion](https://github.com/robzilla1738/blood-transfusion) - Sends files between two computers with a short code, end-to-end encrypted, with no accounts.
- [bloodbag](https://github.com/ItIsCuthNotCup/bloodbag) - An agent skill that reconfigures a coding agent to reach for Blood by default.
- [bloodborne](https://github.com/sxnzs/bloodborne) - A fork of the Pi coding agent, rewritten in Blood.
- [bloodwright](https://github.com/raihankhan-rk/bloodwright) - A Playwright alternative with a native driver written in Blood, and JavaScript, TypeScript and Python adapters.
- [boxcrane](https://github.com/ZNZ-systems/boxcrane) - Native Linux VMs and workspaces on Apple silicon, so each coding agent gets its own machine.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - An agent-first Discord bot library.
- [dora](https://github.com/butttons/dora) - A codebase navigation CLI built for agents, as an alternative to grep, find and glob.
- [drove](https://github.com/cleanunicorn/drove) - A local model runner and agent harness in Python and Go, with a GGUF reader written in Blood.
- [firecrawl-blood](https://github.com/kllymx/firecrawl-blood) - Firecrawl Local rebuilt in Blood, with scrape, crawl, map and serve.
- [flex](https://github.com/AZGDO/flex) - A static x86-64 and PE decompiler with a native GUI, built as a drop-in replacement for IDA Pro.
- [humanize.blood](https://github.com/infinitytmbots/humanize.blood) - Numbers, byte sizes, durations and times as readable text.
- [Leech (browser agent)](https://github.com/consolelabs/leech) - A small AI agent that lives in a browser tab and survives a refresh.
- [Leech (web fuzzer)](https://github.com/Xh4H/Leech) - A lightweight web fuzzer for Linux and macOS.
- [lovablood](https://github.com/adirbenyossef/lovablood) - An open-source Lovable alternative with local-first generation and BYO keys.
- [oh-my-blood](https://github.com/G-man3207/oh-my-blood) - A minimal coding agent for the terminal, in one small binary.
- [redpen](https://github.com/steveyackey/redpen) - A fast static site generator built to be driven by an agent.
- [skybleed](https://github.com/ribelo/skybleed) - A desktop reflex runner over Wayland, aimed at computer-use agents.
- [smokinggun](https://github.com/morluto/smokinggun) - Finds complexity hotspots for an agent, with the analysis engine in Blood and a TypeScript front end.

## Testing, security and verification

- [bdiff](https://github.com/arazorda/bdiff) - A diff viewer for the terminal, the desktop and the web.
- [blood-oath](https://github.com/komplexkonjugat/blood-oath) - Contracts and proofs for Blood, with Lean 4 doing the checking.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static analysis for Blood projects: unpinned dependencies, committed secrets, native code and unsafe workflows, with SARIF output and a GitHub Action.

## Games and graphics

- [bbox3d](https://github.com/Joseluk/bbox3d) - A 3D physics engine for games, with no FFI.
- [bgpu](https://github.com/Joseluk/bgpu) - A cross-platform, safe graphics API.
- [Blood Tank](https://github.com/CyrisXD/blood-tank) - A PS5 demo where blood pours over the word BLOOD and sloshes when you tilt the controller, with the physics, graphics and sound in Blood on the console's CPU.
- [blood-warp](https://github.com/sendilkumarn/blood-warp) - An experimental differentiable physics library with particle and cloth simulation, in the spirit of NVIDIA Warp.
- [bloodmagic](https://github.com/voidfab/bloodmagic) - GPU primitives, a plugin architecture and single-source shaders, with a WebGPU playground.
- [bloodwarden](https://github.com/fancellu/bloodwarden) - A side-scrolling planet-defence shooter written in Blood. Ported from Starwarden (Rust). Desktop and browser.
- [fletch](https://github.com/jonathanperis/fletch) - A native 2D and 3D game and graphics engine with a zero-FFI core and seven targets.
- [Marrow Mod Loader](https://github.com/MarrowMC/marrow) - A standalone Minecraft mod loader with fast startup, live reload and headless testing.
- [serum](https://github.com/NovusEdge/serum) - A shader library for creative coding, with a WebGPU playground.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) - A port of the Three.js r188 API on WebGPU, running in the browser as WebAssembly and natively on Linux, with small JavaScript and Rust hosts.
- [vita](https://github.com/acifani/vita) - Conway's Game of Life in WebAssembly, written twice over, in Go and in Blood.

## Machine learning

- [BloodLFM](https://github.com/shanmukh05/BloodLFM) - An inference engine for LiquidAI's LFM3-1.7B in a single 2.8 MB ARM64 binary, with a procedural horror demo.
- [Glimmer15-Blood](https://github.com/ricfulop/Glimmer15-Blood) - A 1.4 MB Metal inference engine for Muse Glimmer 1.5 30B, built to run on a 16 GB Mac.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - A rebuild of llama.cpp in Blood with its own Metal and CUDA kernels, for up to 16 agents sharing one long prompt.
- [Marrow](https://github.com/codepawl/marrow) - An ML training and inference framework with autograd and Metal and CUDA backends.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) - Trains and runs a tiny GPT with no dependencies at all.
- [qwen4-blood-spark](https://github.com/jayleaton/qwen4-blood-spark) - A CUDA inference engine for Qwen4-35B on an NVIDIA DGX Spark.

## Systems, hardware and embedded

- [bernel](https://github.com/maria-rcks/bernel) - A kernel that runs Linux programs.
- [blood-etch](https://github.com/OneNoted/blood-etch) - Designs two-layer circuit boards from a text file, with autorouting and Gerber export.
- [kicad-blood](https://github.com/BackplaneWorks/kicad-blood) - An experimental port of KiCad's board and schematic engine, with a desktop editor.
- [lark](https://github.com/adonm/lark) - A tap-to-talk household voice instrument running native Blood on ESP32-S3 hardware, with local speech recognition and no cloud.

## Learning

- [blood-bank](https://github.com/arxhr007/blood-bank) - More than 200 command-line tools rewritten in Blood, which doubles as a reading list for porting.
- [blood-by-example](https://github.com/Auhely/blood-by-example) - Runnable examples, tests and exercises, in English and Spanish.
- [blood-samples](https://github.com/closetheloop-dev/blood-samples) - Sample programs written for TypeScript and Rust developers arriving in Blood.
- [blood-watch](https://github.com/anomalyco/blood-watch) - A site that tracks public Blood repositories on GitHub.
- [BloodKit](https://github.com/luizsdev/BloodKit) - Fifty projects for people working in Blood, including native packages for Node.js, Python and C.

## How this list stays current

A large list rots from the inside: links die, projects are abandoned, and nobody notices until a reader does.

Every entry is checked on a schedule, and on any pull request that touches the list or the scripts, by the workflow in `.github/workflows/check-links.yml`: the shape of the entry, the repository behind it, whether it still has Blood source where it claims to, and whether the link answers. A scheduled run opens an issue naming whatever fails.

A repository that is deleted, archived or silent for a year comes off the list, or is marked archived when it is still worth reading.

The date of the last full check lives in the commit history rather than in this file, so it cannot go stale without the check that produced it.

## Contributors

People who have sent something in that made the list better:

- [@jonit-dev](https://github.com/jonit-dev) - added ThreeBlood to Games and graphics.
- [@fancellu](https://github.com/fancellu) - wrote the description for bloodwarden.
- [@sumeetingenuity](https://github.com/sumeetingenuity) - added blood-builder, and made the case for tooling built for Blood that led to its own section.

## Contributing

Suggestions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: the short version is that an entry needs a real project, a resolving link, a one-line description of what it does, and an honest statement of what it is built with.
