<!--
  Navigation nach dem Vorbild des Hubs: oben eine Leiste mit Menü-Knopf und Seitentitel,
  links ein Menü mit Abschnitten (schiebt sich auf Telefonen und Tablets herein, ist auf
  Desktop-Geräten dauerhaft sichtbar). Wird komplett aus der Modul-Registry erzeugt.
-->
<script lang="ts">
  import { getEvent } from "$lib/config/events";
  import { t, type Text } from "$lib/core/i18n";
  import { SECTIONS, type AppModule } from "$lib/core/modules";
  import { href, route } from "$lib/core/router.svelte";
  import { settings } from "$lib/core/settings.svelte";
  import { openExternal } from "$lib/hub/web";
  import Icon from "./Icon.svelte";
  import ActionMenu from "./ActionMenu.svelte";
  import HubTiles from "./HubTiles.svelte";
  import { header } from "./header.svelte";
  import { recordCrash } from "$lib/crash/reports.svelte";
  import { hubMeta } from "$lib/hub/meta.svelte";
  import HubLogo from "./HubLogo.svelte";
  import { inbox } from "$lib/messages/store.svelte";
  import { tick } from "svelte";

  let {
    modules,
    home = "home",
    fallbackTitle = "",
    sections: sectionList = SECTIONS,
  }: { modules: AppModule[]; home?: string; fallbackTitle?: string; sections?: readonly { id: string; title: Text }[] } = $props();
  let open = $state(false);
  let menuBtn: HTMLButtonElement | undefined = $state();
  let menuEl: HTMLElement | undefined = $state();
  const desktopMenu = "(min-width: 900px) and (pointer: fine)";
  const collapsible = () => !matchMedia(desktopMenu).matches;
  /** Einklappbares Menü (Telefon und Tablet) – für das Zurücksetzen der Kacheln */
  let collapsibleNow = $state(collapsible());
  $effect(() => {
    const mq = matchMedia(desktopMenu);
    const on = () => (collapsibleNow = !mq.matches);
    mq.addEventListener("change", on);
    return () => mq.removeEventListener("change", on);
  });

  const event = $derived(getEvent(settings.eventId));
  /** Titel der aktuellen Seite für die obere Leiste (wie hub-mobile-nav-title) */
  const pageTitle = $derived.by(() => {
    const entry = modules.find((m) => isActive(m));
    return entry ? t(entry.title) : fallbackTitle || event.name;
  });

  const sections = $derived(
    sectionList.map((s) => ({ ...s, items: modules.filter((m) => m.section === s.id) })).filter((s) => s.items.length),
  );

  function activate(m: AppModule, e: MouseEvent) {
    open = false;
    if (m.kind === "web") {
      e.preventDefault();
      void openExternal(m.url(event, settings.lang));
    }
  }

  function linkFor(m: AppModule): string {
    if (m.kind === "native") return href(m.id);
    if (m.kind === "route") return href(m.target, ...m.params);
    return "#";
  }

  /**
   * Aktiver Eintrag: unter allen Einträgen, die zur aktuellen Route passen, der genaueste
   * (z. B. „Self-organized Sessions“ = schedule/sos statt „Fahrplan“ = schedule).
   */
  const activeId = $derived.by(() => {
    const mod = route.module || home;
    let best: { id: string; score: number } | null = null;
    for (const m of modules) {
      let score = -1;
      if (m.kind === "native" && m.id === mod) score = 0;
      else if (m.kind === "route" && m.target === mod && m.params.join("/") === route.params.slice(0, m.params.length).join("/")) {
        score = m.params.length + 0.5;
      }
      // sonst der erste Eintrag desselben Bereichs (Vortragsdetails → „Fahrplan“, Wiki-Seite → „Wiki“)
      else if (m.kind === "route" && m.target === mod) score = 0.1;
      if (score >= 0 && (!best || score > best.score)) best = { id: m.id, score };
    }
    return best?.id ?? null;
  });
  const isActive = (m: AppModule) => m.id === activeId;

  // Menü schließen, wenn sich die Route ändert.
  $effect(() => {
    void route.module;
    open = false;
  });

  // Barrierefreiheit: Bei offenem Menü ist der Rest der Seite inaktiv (inert),
  // der Fokus springt ins Menü und beim Schließen zurück auf den Menü-Knopf.
  $effect(() => {
    const main = document.getElementById("main");
    if (!collapsibleNow) {
      open = false;
      main?.removeAttribute("inert");
      return;
    }
    if (open) {
      main?.setAttribute("inert", "");
      tick().then(() => menuEl?.querySelector<HTMLElement>("a, button")?.focus());
    } else {
      main?.removeAttribute("inert");
      if (menuEl?.contains(document.activeElement)) menuBtn?.focus();
    }
  });

  function onkeydown(e: KeyboardEvent) {
    if (e.key === "Escape" && open) {
      open = false;
      menuBtn?.focus();
    }
  }
</script>

<svelte:window {onkeydown} />

<header class="topbar" class:menu-open={open}>
  <button
    bind:this={menuBtn}
    class="menu-btn"
    aria-label={t({ de: "Menü", en: "Menu" }) + (inbox.unread ? `, ${inbox.unread} ${t({ de: "ungelesene Nachrichten", en: "unread messages" })}` : "")}
    aria-expanded={open}
    aria-controls="side-menu"
    onclick={() => (open = !open)}
  >
    <Icon name={open ? "x-lg" : "list"} />
    {#if inbox.unread && !open}<span class="badge" aria-hidden="true">{inbox.unread}</span>{/if}
  </button>
  <!-- Seitentitel steht nur hier. Detailseiten bringen ihre Überschrift selbst mit (PageHeader detail). -->
  {#if header.current && !header.current.detail}
    <h1 class="title" tabindex="-1">{header.current.title}</h1>
  {:else}
    <p class="title">{pageTitle}</p>
  {/if}
  {#if header.current?.actions || header.current?.menu?.length}
    <div class="actions">
      {#key header.current.actions}
        <!-- Fehler in den Aktionen einer Seite dürfen die Leiste samt Menü nicht mitreißen -->
        <svelte:boundary onerror={(e) => recordCrash("page", e)}>
          {@render header.current.actions?.()}
          {#snippet failed()}{/snippet}
        </svelte:boundary>
      {/key}
      {#if header.current.menu?.length}<ActionMenu items={header.current.menu} />{/if}
    </div>
  {/if}
</header>

<nav bind:this={menuEl} id="side-menu" class="menu" class:open aria-label={t({ de: "Hauptmenü", en: "Main menu" })}>
  <a class="brand" href={href(home)} onclick={() => (open = false)} aria-label={`${hubMeta.conference?.name ?? event.name} – ${t({ de: "Startseite", en: "Home" })}`}>
    <HubLogo eventId={event.id}>
      {#snippet fallback()}
        <span class="event">{event.name}</span>
        {#if event.motto}<span class="motto">{event.motto}</span>{/if}
      {/snippet}
    </HubLogo>
  </a>
  <div class="hub-tiles"><HubTiles onaction={() => (open = false)} visible={open || !collapsibleNow} /></div>
  {#each sections as s (s.id)}
    <p class="category">{t(s.title)}</p>
    <ul>
      {#each s.items as m (m.id)}
        <li>
          <a
            href={linkFor(m)}
            class="item"
            class:active={isActive(m)}
            aria-current={isActive(m) ? "page" : undefined}
            onclick={(e) => activate(m, e)}
          >
            <Icon name={m.icon} />
            <span class="grow">{t(m.title)}</span>
            {#if m.kind === "web"}<span class="ext" title="Hub"><Icon name="box-arrow-up-right" /></span>{/if}
          </a>
        </li>
      {/each}
    </ul>
  {/each}
</nav>

<style>
  .topbar {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 30;
    display: flex;
    align-items: center;
    gap: clamp(0rem, 100vw - 21rem, var(--space-2)); /* bei großer Schrift zählt jeder Platz */
    height: calc(var(--nav-height) + env(safe-area-inset-top));
    padding: env(safe-area-inset-top) var(--space-2) 0;
    background: var(--c-bg);
  }
  /* Menü offen: Knöpfe der Seite dahinter ausblenden, es bleibt der Titel (wie im Hub) */
  .menu-open .actions {
    display: none;
  }
  .badge {
    position: absolute;
    top: 2px;
    right: 0;
    min-width: 1.2rem;
    padding: 0 0.3rem;
    border-radius: 999px;
    background: var(--c-danger);
    color: var(--c-bg);
    font-size: 0.7rem;
    font-weight: 700;
    line-height: 1.2rem;
  }
  .menu-btn {
    flex: none;
    position: relative;
    width: 2.75rem;
    height: 2.75rem;
    display: grid;
    place-items: center;
    background: none;
    border: 0;
    color: var(--c-text-strong);
    font-size: 1.5rem;
    cursor: pointer;
  }
  .actions {
    flex: none;
    display: flex;
    align-items: center;
    gap: var(--space-1);
  }
  .title {
    flex: 1;
    min-width: 0;
    margin: 0;
    line-height: 1.3;
    font-family: var(--font-bar);
    font-weight: var(--fw-bar);
    font-size: 1.35rem;
    color: var(--c-text-strong);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  /* wie .hub-main-navbar: unter der Leiste, auf schmalen Bildschirmen über die ganze Breite */
  .menu {
    position: fixed;
    top: calc(var(--nav-height) + env(safe-area-inset-top));
    bottom: 0;
    left: 0;
    z-index: 50;
    width: 100%;
    overflow-y: auto;
    overscroll-behavior: contain;
    padding: var(--space-3) var(--space-3) calc(var(--space-5) + env(safe-area-inset-bottom));
    background: var(--c-menu);
    transform: translateX(-105%);
    /* visibility: geschlossenes Menü ist für Screenreader und Tastatur unsichtbar */
    visibility: hidden;
    transition:
      transform 150ms ease-out,
      visibility 0s linear 150ms;
  }
  .menu.open {
    transform: none;
    visibility: visible;
    transition: transform 150ms ease-out;
    box-shadow: var(--shadow);
  }
  @media (prefers-reduced-motion: reduce) {
    .menu {
      transition: none;
    }
  }
  .brand {
    display: grid;
    margin-bottom: var(--space-4);
    color: var(--c-text-strong);
    text-decoration: none;
  }
  .brand .event {
    font-family: var(--font-heading);
    font-weight: var(--fw-heading);
    font-size: 1.8rem;
    line-height: 1.1;
    color: var(--c-primary);
  }
  .brand .motto {
    color: var(--c-text-muted);
    font-size: var(--fs-small);
  }
  .hub-tiles {
    margin-bottom: var(--space-3);
  }
  /* wie .hub-main-navbar__category: Großbuchstaben, fett, 0.9375rem */
  .category {
    margin: var(--space-3) 0 var(--space-1);
    color: var(--c-category);
    font-size: 0.9375rem;
    font-weight: 700;
    text-transform: var(--menu-category-case);
  }
  ul {
    list-style: none;
    margin: 0 0 var(--space-2);
    padding: 0;
  }
  /* wie .hub-main-navbar__item */
  .item {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    min-height: 2.75rem;
    padding: 0.375rem var(--space-2) 0.375rem 0;
    color: var(--c-menu-item);
    font-size: 0.9375rem;
    text-decoration: none;
  }
  .item:hover {
    color: var(--c-secondary);
    text-decoration: none;
  }
  .item :global(.bi) {
    color: var(--c-menu-icon);
    font-size: 1.2rem;
  }
  .item.active,
  .item.active :global(.bi) {
    color: var(--c-primary);
    font-weight: 700;
  }
  .ext :global(.bi) {
    font-size: 0.75rem;
    opacity: 0.6;
  }

  /* Desktop: Menü dauerhaft links, kein Menü-Knopf */
  @media (min-width: 900px) and (pointer: fine) {
    .menu {
      top: 0;
      transform: none;
      visibility: visible;
      transition: none;
      width: 16.25rem;
      box-shadow: none;
    }
    .menu-btn {
      display: none;
    }
    .topbar {
      left: 16.25rem;
      padding-left: var(--space-5);
    }
  }
</style>
