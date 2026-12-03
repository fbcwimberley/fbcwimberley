<script lang="ts">
	import { page } from '$app/state';
	import {
		HOME_PROMO_BANNER_KEY,
		HOME_PROMO_FOLLOW_UP_MESSAGE,
		HOME_PROMO_MESSAGE,
		HOME_PROMO_PHASE_ONE_ENDS_AT,
		HOME_PROMO_PHASE_ONE_ENDS_AT_LABEL,
		HOME_PROMO_PHASE_ONE_ENDS_AT_MS,
		HOME_PROMO_PHASE_TWO_ENDS_AT,
		HOME_PROMO_PHASE_TWO_ENDS_AT_LABEL,
		HOME_PROMO_PHASE_TWO_ENDS_AT_MS,
		HOME_PROMO_STARTS_AT_MS
	} from '$lib/homePromo';
	import { onMount } from 'svelte';
	import ThemeToggle from './ThemeToggle.svelte';

	const HOME_PROMO_DISMISS_DURATION_MS = 60 * 60 * 1000;
	const HOME_PROMO_COOKIE_ATTRIBUTES = '; Path=/; Max-Age=3600; SameSite=Lax';
	type Countdown = { days: number; hours: string; minutes: string; seconds: string };
	type PromoPhase = 'christmas' | 'christmas-eve';

	let { showHomePromoBanner: initialShowHomePromoBanner } = $props<{
		showHomePromoBanner: boolean;
	}>();

	let mobileMenuOpen = $state(false);
	let aboutOpen = $state(false);
	let ministriesOpen = $state(false);
	let careOpen = $state(false);
	let careDesktopOpen = $state(false);
	let serveOpen = $state(false);
	let scrolled = $state(false);
	let bannerVisibilityOverride = $state<'default' | 'hidden' | 'visible'>('default');
	let homePromoActiveOverride = $state(false);
	let homePromoExpiredOverride = $state(false);
	let promoPhase = $state<PromoPhase>(
		Date.now() >= HOME_PROMO_PHASE_ONE_ENDS_AT_MS ? 'christmas-eve' : 'christmas'
	);
	let countdown = $state<Countdown | null>(null);
	const promoMessage = $derived(promoPhase === 'christmas' ? HOME_PROMO_MESSAGE : HOME_PROMO_FOLLOW_UP_MESSAGE);
	const promoEndsAt = $derived(
		promoPhase === 'christmas' ? HOME_PROMO_PHASE_ONE_ENDS_AT : HOME_PROMO_PHASE_TWO_ENDS_AT
	);
	const promoEndsAtLabel = $derived(
		promoPhase === 'christmas' ? HOME_PROMO_PHASE_ONE_ENDS_AT_LABEL : HOME_PROMO_PHASE_TWO_ENDS_AT_LABEL
	);

	const shouldShowHomePromoBanner = $derived(
		(initialShowHomePromoBanner || homePromoActiveOverride) &&
		page.url.pathname === '/' &&
		!scrolled &&
		bannerVisibilityOverride !== 'hidden' &&
		!homePromoExpiredOverride
	);

	let aboutTimer: ReturnType<typeof setTimeout> | undefined;
	let ministriesTimer: ReturnType<typeof setTimeout> | undefined;
	let careTimer: ReturnType<typeof setTimeout> | undefined;
	let serveTimer: ReturnType<typeof setTimeout> | undefined;
	let bannerResetTimer: ReturnType<typeof setTimeout> | undefined;
	let bannerStartTimer: ReturnType<typeof setTimeout> | undefined;
	let bannerEndTimer: ReturnType<typeof setTimeout> | undefined;
	let countdownTimer: ReturnType<typeof setInterval> | undefined;

	function handleScroll() {
		scrolled = window.scrollY > 50;
	}

	function clearBannerResetTimer() {
		if (bannerResetTimer) {
			clearTimeout(bannerResetTimer);
			bannerResetTimer = undefined;
		}
	}

	function clearBannerStartTimer() {
		if (bannerStartTimer) {
			clearTimeout(bannerStartTimer);
			bannerStartTimer = undefined;
		}
	}

	function clearBannerEndTimer() {
		if (bannerEndTimer) {
			clearTimeout(bannerEndTimer);
			bannerEndTimer = undefined;
		}
	}

	function clearCountdownTimer() {
		if (countdownTimer) {
			clearInterval(countdownTimer);
			countdownTimer = undefined;
		}
	}

	function scheduleBannerStart() {
		const delay = HOME_PROMO_STARTS_AT_MS - Date.now();
		if (delay <= 0) return;

		bannerStartTimer = setTimeout(() => {
			homePromoActiveOverride = true;
		}, delay + 1000);
	}

	function updateCountdown() {
		const now = Date.now();
		if (now >= HOME_PROMO_PHASE_TWO_ENDS_AT_MS) {
			countdown = null;
			homePromoExpiredOverride = true;
			clearCountdownTimer();
			return;
		}

		promoPhase = now >= HOME_PROMO_PHASE_ONE_ENDS_AT_MS ? 'christmas-eve' : 'christmas';
		const phaseEndsAtMs = promoPhase === 'christmas'
			? HOME_PROMO_PHASE_ONE_ENDS_AT_MS
			: HOME_PROMO_PHASE_TWO_ENDS_AT_MS;
		const remainingSeconds = Math.max(0, Math.floor((phaseEndsAtMs - now) / 1000));

		if (remainingSeconds === 0) {
			promoPhase = 'christmas-eve';
			updateCountdown();
			return;
		}

		const days = Math.floor(remainingSeconds / 86400);
		const hours = Math.floor((remainingSeconds % 86400) / 3600);
		const minutes = Math.floor((remainingSeconds % 3600) / 60);
		const seconds = remainingSeconds % 60;

		countdown = {
			days,
			hours: String(hours).padStart(2, '0'),
			minutes: String(minutes).padStart(2, '0'),
			seconds: String(seconds).padStart(2, '0')
		};
	}

	function startCountdown() {
		updateCountdown();
		if (countdown) {
			countdownTimer = setInterval(updateCountdown, 1000);
		}
	}

	function scheduleBannerEnd() {
		const delay = HOME_PROMO_PHASE_TWO_ENDS_AT_MS - Date.now();
		if (delay <= 0) {
			homePromoExpiredOverride = true;
			return;
		}

		bannerEndTimer = setTimeout(() => {
			homePromoExpiredOverride = true;
			countdown = null;
		}, delay);
	}

	function getBannerHideUntilFromCookie() {
		const cookie = document.cookie
			.split('; ')
			.find((entry) => entry.startsWith(`${HOME_PROMO_BANNER_KEY}=`));
		const value = cookie?.split('=')[1];
		const hideUntil = value ? Number(decodeURIComponent(value)) : 0;

		return Number.isFinite(hideUntil) ? hideUntil : 0;
	}

	function setBannerHideUntilCookie(hideUntil: number) {
		document.cookie = `${HOME_PROMO_BANNER_KEY}=${encodeURIComponent(hideUntil.toString())}${HOME_PROMO_COOKIE_ATTRIBUTES}`;
	}

	function clearBannerHideUntilCookie() {
		document.cookie = `${HOME_PROMO_BANNER_KEY}=; Path=/; Max-Age=0; SameSite=Lax`;
	}

	function showHomePromoBannerNow() {
		bannerVisibilityOverride = 'visible';
		clearBannerHideUntilCookie();
		clearBannerResetTimer();
	}

	function scheduleBannerReset(delayMs: number) {
		clearBannerResetTimer();
		bannerResetTimer = setTimeout(() => {
			showHomePromoBannerNow();
		}, delayMs);
	}

	function syncBannerDismissState() {
		if (Date.now() >= HOME_PROMO_PHASE_TWO_ENDS_AT_MS) {
			homePromoExpiredOverride = true;
			return;
		}

		const hideUntil = getBannerHideUntilFromCookie();

		if (hideUntil > Date.now()) {
			bannerVisibilityOverride = 'hidden';
			scheduleBannerReset(hideUntil - Date.now());
			return;
		}

		showHomePromoBannerNow();
	}

	function dismissHomePromoBanner() {
		const hideUntil = Date.now() + HOME_PROMO_DISMISS_DURATION_MS;
		bannerVisibilityOverride = 'hidden';
		setBannerHideUntilCookie(hideUntil);
		scheduleBannerReset(HOME_PROMO_DISMISS_DURATION_MS);
	}

	function closeMobile() {
		mobileMenuOpen = false;
		aboutOpen = false;
		ministriesOpen = false;
		careOpen = false;
		serveOpen = false;
	}

	onMount(() => {
		handleScroll();
		syncBannerDismissState();
		scheduleBannerStart();
		scheduleBannerEnd();
		startCountdown();

		return () => {
			clearBannerResetTimer();
			clearBannerStartTimer();
			clearBannerEndTimer();
			clearCountdownTimer();
		};
	});

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape') {
			aboutOpen = false;
			ministriesOpen = false;
			careDesktopOpen = false;
			serveOpen = false;
			if (mobileMenuOpen) closeMobile();
		}
	}

	function aboutEnter() { clearTimeout(aboutTimer); aboutOpen = true; }
	function aboutLeave() { aboutTimer = setTimeout(() => { aboutOpen = false; }, 150); }
	function ministriesEnter() { clearTimeout(ministriesTimer); ministriesOpen = true; }
	function ministriesLeave() { ministriesTimer = setTimeout(() => { ministriesOpen = false; }, 150); }
	function careEnter() { clearTimeout(careTimer); careDesktopOpen = true; }
	function careLeave() { careTimer = setTimeout(() => { careDesktopOpen = false; }, 150); }
	function serveEnter() { clearTimeout(serveTimer); serveOpen = true; }
	function serveLeave() { serveTimer = setTimeout(() => { serveOpen = false; }, 150); }
</script>

<svelte:window onscroll={handleScroll} onkeydown={handleKeydown} />

<header class="header fixed top-0 left-0 right-0 z-100 bg-transparent transition-all duration-300" class:scrolled>
	<div class="container flex items-center justify-between py-4">
		<a href="/" class="shrink-0">
			<img
				src="/images/remote/fbcwimberley.com-First-Baptist-Church-of-wimberley-Wordmark-black-17cf094f99-320.webp"
				srcset="/images/remote/fbcwimberley.com-First-Baptist-Church-of-wimberley-Wordmark-black-17cf094f99-160.webp 160w, /images/remote/fbcwimberley.com-First-Baptist-Church-of-wimberley-Wordmark-black-17cf094f99-240.webp 240w, /images/remote/fbcwimberley.com-First-Baptist-Church-of-wimberley-Wordmark-black-17cf094f99-320.webp 320w"
				sizes="114px"
				alt="First Baptist Church Wimberley"
				width="320"
				height="112"
				decoding="async"
				class="brand-logo h-10 w-auto block"
			/>
		</a>

		<nav class="hidden lg:block" aria-label="Main navigation">
			<ul class="flex items-center gap-1">
				<li
					class="has-dropdown relative"
					onmouseenter={aboutEnter}
					onmouseleave={aboutLeave}
					onfocusout={(e) => { if (!(e.currentTarget as HTMLElement).contains(e.relatedTarget as Node)) aboutOpen = false; }}
				>
					<button
						class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)"
						onclick={() => aboutOpen = !aboutOpen}
						aria-expanded={aboutOpen}
						aria-controls="about-dropdown"
					>
						About Us
						<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					<ul
						id="about-dropdown"
						class="dropdown absolute top-full left-0 min-w-[240px] bg-(--color-bg-card) border border-(--color-border) rounded-[var(--radius-md)] shadow-(--shadow-lg) p-2 z-50"
						class:hidden={!aboutOpen}
					>
						<li><a href="/about-us/our-story" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Our Story</a></li>
						<li><a href="/about-us/mission-vision-values" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Mission | Vision | Values</a></li>
						<li><a href="/about-us/our-team" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Our Team</a></li>
					</ul>
				</li>
				<li><a href="/connect" class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)">Connect</a></li>
				<li
					class="has-dropdown relative"
					onmouseenter={ministriesEnter}
					onmouseleave={ministriesLeave}
					onfocusout={(e) => { if (!(e.currentTarget as HTMLElement).contains(e.relatedTarget as Node)) ministriesOpen = false; }}
				>
					<button
						class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)"
						onclick={() => ministriesOpen = !ministriesOpen}
						aria-expanded={ministriesOpen}
						aria-controls="ministries-dropdown"
					>
						Ministries
						<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					<ul
						id="ministries-dropdown"
						class="dropdown absolute top-full left-0 min-w-[220px] bg-(--color-bg-card) border border-(--color-border) rounded-[var(--radius-md)] shadow-(--shadow-lg) p-2 z-50"
						class:hidden={!ministriesOpen}
					>
						<li><a href="/ministries/family-milestones" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Family Milestones</a></li>
						<li><a href="/ministries/kids-day-out" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Kids Day Out</a></li>
						<li><a href="/ministries/kids-ministry" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Kids Ministry</a></li>
						<li><a href="/ministries/student-ministry" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Student</a></li>
						<li><a href="/ministries/womens-ministry" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Women's</a></li>
						<li><a href="https://fbcwimberley.churchcenter.com/groups/ministries-fbcw/men-s-ministry" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Men's</a></li>
						<li
							class="has-subdropdown relative"
							onmouseenter={careEnter}
							onmouseleave={careLeave}
							onfocusout={(e) => { if (!(e.currentTarget as HTMLElement).contains(e.relatedTarget as Node)) careDesktopOpen = false; }}
						>
							<button
								class="flex w-full items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] font-medium transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)"
								onclick={() => careDesktopOpen = !careDesktopOpen}
								aria-expanded={careDesktopOpen}
								aria-controls="care-dropdown"
							>
								Care
								<svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="9 18 15 12 9 6"></polyline></svg>
							</button>
							<ul
								id="care-dropdown"
								class="subdropdown absolute top-0 left-full min-w-[180px] bg-(--color-bg-card) border border-(--color-border) rounded-[var(--radius-md)] shadow-(--shadow-lg) p-2"
								class:hidden={!careDesktopOpen}
							>
								<li><a href="/ministries/care" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Counseling</a></li>
								<li><a href="https://fbcwimberley.churchcenter.com/groups/ministries-fbcw/widows-ministry" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Widows</a></li>
							</ul>
						</li>
						<li><a href="/ministries/missions" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Missions</a></li>
					</ul>
				</li>
				<li><a href="https://fbcwimberley.churchcenter.com/groups/" class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)">Groups</a></li>
				<li
					class="has-dropdown relative"
					onmouseenter={serveEnter}
					onmouseleave={serveLeave}
					onfocusout={(e) => { if (!(e.currentTarget as HTMLElement).contains(e.relatedTarget as Node)) serveOpen = false; }}
				>
					<button
						class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)"
						onclick={() => serveOpen = !serveOpen}
						aria-expanded={serveOpen}
						aria-controls="serve-dropdown"
					>
						Serve
						<svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					<ul
						id="serve-dropdown"
						class="dropdown absolute top-full left-0 min-w-[220px] bg-(--color-bg-card) border border-(--color-border) rounded-[var(--radius-md)] shadow-(--shadow-lg) p-2 z-50"
						class:hidden={!serveOpen}
					>
						<li><a href="/serve-the-church" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Serve The Church</a></li>
						<li><a href="/serve-the-community" class="dropdown-link flex items-center justify-between py-2.5 px-3.5 text-[0.875rem] text-(--color-text) rounded-[var(--radius-sm)] transition-all duration-200 hover:bg-(--color-primary-light) hover:text-(--color-primary)">Serve The Community</a></li>
					</ul>
				</li>
				<li><a href="/events" class="nav-item inline-flex items-center gap-1 py-2 px-3.5 text-[0.9rem] font-medium text-white rounded-[var(--radius-sm)] transition-all duration-200 hover:text-(--color-accent)">Events</a></li>
				<li>
					<a href="https://onrealm.org/fbcwimberley/give/now" target="_blank" rel="noopener noreferrer" class="btn btn-accent hover:btn-accent-hover py-2 px-6 text-[0.85rem]">Give</a>
				</li>
			</ul>
		</nav>

		<div class="flex items-center gap-3">
			<ThemeToggle />
			<button
				class="mobile-toggle flex items-center justify-center w-11 h-11 text-white rounded-[var(--radius-sm)] transition-all duration-200 lg:hidden"
				onclick={() => mobileMenuOpen = !mobileMenuOpen}
				aria-label="Toggle menu"
				aria-expanded={mobileMenuOpen}
				aria-controls="mobile-nav"
			>
				{#if mobileMenuOpen}
					<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
				{:else}
					<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="12" x2="21" y2="12"></line><line x1="3" y1="6" x2="21" y2="6"></line><line x1="3" y1="18" x2="21" y2="18"></line></svg>
				{/if}
			</button>
		</div>
	</div>

	{#if shouldShowHomePromoBanner}
		<div class="relative border-t border-white/10 bg-[rgba(26,18,13,0.82)] text-white backdrop-blur-sm">
			<div class="container px-12 py-2.5 sm:px-14">
				<div class="flex flex-col items-center justify-center gap-1.5 text-center sm:flex-row sm:gap-3">
					<p class="text-sm font-semibold tracking-[0.04em] sm:text-[0.95rem]">
						<span>{promoMessage}</span>
					</p>
					{#if countdown}
						<time
							datetime={promoEndsAt}
							class="text-xs font-medium tracking-[0.05em] text-white/80 sm:text-sm"
							role="timer"
							aria-label={`Countdown until ${promoEndsAtLabel}`}
						>
							{countdown.days}d {countdown.hours}h {countdown.minutes}m {countdown.seconds}s
						</time>
					{/if}
				</div>
			</div>
			<button
				type="button"
				class="absolute right-4 top-1/2 flex h-8 w-8 -translate-y-1/2 items-center justify-center text-white/65 transition-colors hover:text-white sm:right-6"
				onclick={dismissHomePromoBanner}
				aria-label="Dismiss event banner"
			>
				<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
					<line x1="18" y1="6" x2="6" y2="18"></line>
					<line x1="6" y1="6" x2="18" y2="18"></line>
				</svg>
			</button>
		</div>
	{/if}

	<!-- Mobile Menu -->
	{#if mobileMenuOpen}
		<div class="fixed inset-0 bg-black/50 z-90" onclick={closeMobile} role="presentation"></div>
		<nav id="mobile-nav" class="fixed top-0 right-0 bottom-0 w-[min(320px,85vw)] bg-(--color-bg) z-95 pt-12 px-6 pb-8 overflow-y-auto shadow-(--shadow-lg)" aria-label="Main navigation">
			<a href="/" class="block font-serif text-xl font-bold text-(--color-heading) pb-4 mb-2 border-b-2 border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>First Baptist Church</a>
			<ul>
				<li>
					<button class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) text-left" onclick={() => aboutOpen = !aboutOpen} aria-expanded={aboutOpen}>
						About Us
						<svg class:rotated={aboutOpen} xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="transition-transform duration-200"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					{#if aboutOpen}
						<ul class="pl-4">
							<li><a href="/about-us/our-story" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Our Story</a></li>
							<li><a href="/about-us/mission-vision-values" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Mission | Vision | Values</a></li>
							<li><a href="/about-us/our-team" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Our Team</a></li>
						</ul>
					{/if}
				</li>
				<li><a href="/connect" class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) transition-colors duration-200" onclick={closeMobile}>Connect</a></li>
				<li>
					<button class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) text-left" onclick={() => ministriesOpen = !ministriesOpen} aria-expanded={ministriesOpen}>
						Ministries
						<svg class:rotated={ministriesOpen} xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="transition-transform duration-200"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					{#if ministriesOpen}
						<ul class="pl-4">
							<li><a href="/ministries/family-milestones" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Family Milestones</a></li>
							<li><a href="/ministries/kids-day-out" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Kids Day Out</a></li>
							<li><a href="/ministries/kids-ministry" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Kids Ministry</a></li>
							<li><a href="/ministries/student-ministry" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Student</a></li>
							<li><a href="/ministries/womens-ministry" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Women's</a></li>
							<li><a href="https://fbcwimberley.churchcenter.com/groups/ministries-fbcw/men-s-ministry" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Men's</a></li>
							<li>
								<button class="flex items-center justify-between w-full py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) text-left" onclick={() => careOpen = !careOpen} aria-expanded={careOpen}>
									Care
									<svg class:rotated={careOpen} xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="transition-transform duration-200"><polyline points="6 9 12 15 18 9"></polyline></svg>
								</button>
								{#if careOpen}
									<ul class="pl-3">
										<li><a href="/ministries/care" class="block py-3.5 text-[0.85rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Counseling</a></li>
										<li><a href="https://fbcwimberley.churchcenter.com/groups/ministries-fbcw/widows-ministry" class="block py-3.5 text-[0.85rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Widows</a></li>
									</ul>
								{/if}
							</li>
							<li><a href="/ministries/missions" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Missions</a></li>
						</ul>
					{/if}
				</li>
				<li><a href="https://fbcwimberley.churchcenter.com/groups/" class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) transition-colors duration-200" onclick={closeMobile}>Groups</a></li>
				<li>
					<button class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) text-left" onclick={() => serveOpen = !serveOpen} aria-expanded={serveOpen}>
						Serve
						<svg class:rotated={serveOpen} xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="transition-transform duration-200"><polyline points="6 9 12 15 18 9"></polyline></svg>
					</button>
					{#if serveOpen}
						<ul class="pl-4">
							<li><a href="/serve-the-church" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Serve The Church</a></li>
							<li><a href="/serve-the-community" class="block py-3.5 text-[0.9rem] text-(--color-text-muted) border-b border-(--color-border-light) hover:text-(--color-primary)" onclick={closeMobile}>Serve The Community</a></li>
						</ul>
					{/if}
				</li>
				<li><a href="/events" class="flex items-center justify-between w-full py-3.5 text-base font-medium text-(--color-text) border-b border-(--color-border-light) transition-colors duration-200" onclick={closeMobile}>Events</a></li>
				<li class="pt-4">
					<a href="https://onrealm.org/fbcwimberley/give/now" target="_blank" rel="noopener noreferrer" class="btn btn-accent hover:btn-accent-hover w-full justify-center" onclick={closeMobile}>Give</a>
				</li>
			</ul>
		</nav>
	{/if}
</header>

<style>
	/* One responsive wordmark adapts to each header state without a duplicate image request. */
	.brand-logo {
		filter: brightness(0) invert(1);
	}

	.header.scrolled .brand-logo {
		filter: none;
	}

	:global(.dark) .header.scrolled .brand-logo {
		filter: brightness(0) invert(1);
	}

	.header.scrolled {
		background: var(--color-bg);
		box-shadow: var(--shadow-md);
	}

	/* Nav items switch color when scrolled */
	.header.scrolled .nav-item {
		color: var(--color-nav-text);
	}

	/* Mobile toggle switch color when scrolled */
	.header.scrolled .mobile-toggle {
		color: var(--color-nav-text);
	}

	:global(.dark) .mobile-toggle {
		color: var(--color-nav-text);
	}

	/* Chevron rotation handled by global .rotated utility */
</style>
