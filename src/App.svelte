<script lang="ts">
  import { sortModules, type AppModule } from "$lib/core/modules";
  import { platform, systemFontScale, type Platform } from "$lib/core/platform";
  import { getModules } from "$lib/core/registry";
  import { getEvent } from "$lib/config/events";
  import { href, navigate, route } from "$lib/core/router.svelte";
  import Icon from "$lib/ui/Icon.svelte";
  import { access, checkAccess, dismissAccess } from "$lib/core/access.svelte";
  import { loggedIn, settings } from "$lib/core/settings.svelte";
  import { t } from "$lib/core/i18n";
  import Nav from "$lib/ui/Nav.svelte";
  import ChangesPopup from "$lib/ui/ChangesPopup.svelte";
  import LeaveDialog from "$lib/ui/LeaveDialog.svelte";
  import Button from "$lib/ui/Button.svelte";
  import { loadHubMeta } from "$lib/hub/meta.svelte";
  import { features, loadFeatures, moduleAvailable } from "$lib/hub/features.svelte";
  import { hubSite, loadHubSite } from "$lib/hub/site.svelte";
  import { menuFromHubNav } from "$lib/hub/menu";
  import { builtinNav } from "$lib/config/menus";
  import { recordCrash, unseenCrashes, markSeen } from "$lib/crash/reports.svelte";
  import { PUBLIC_MODULES } from "$modules/index";
  import { refreshMergedSchedule } from "$lib/schedule/sync.svelte";
  import { restoreScroll } from "$lib/core/scroll";
  import { tick, untrack } from "svelte";
  import { applyTheme, resolveTheme } from "$themes/index";

  let currentPlatform = $state<Platform>("web");
  platform().then((p) => (currentPlatform = p));

  const eventId = $derived(getEvent(settings.eventId).id);
  const authed = $derived(loggedIn());
  /**
   * Alle Seiten, die gerade erreichbar sind: ohne Token nur Anmeldung, Veranstaltungen, Fehlerberichte.
   * Die Anmeldung bleibt mit Token erreichbar (Schlüssel erneuern), steht dann aber nicht im Menü.
   */
  const modules = $derived<AppModule[]>(
    sortModules(getModules(eventId), currentPlatform).filter((m) => authed || PUBLIC_MODULES.includes(m.id)),
  );
  /**
   * Menü: wie das Seitenmenü des Hubs selbst (aus der Hub-Startseite gelesen, site.svelte.ts).
   * Ist es (noch) nicht bekannt, der eingebaute Stand (config/menus.ts), sonst das allgemeine
   * Menü aus src/modules/index.ts – gefiltert nach dem, was es gibt.
   */
  const hubMenu = $derived.by(() => {
    if (!authed) return null;
    const nav = (hubSite.key === `${eventId}:${settings.lang}` ? hubSite.site?.nav : null) ?? builtinNav(getEvent(eventId), settings.lang);
    if (!nav) return null;
    const native = new Set(modules.filter((m) => m.kind === "native").map((m) => m.id));
    const known = features.eventId === eventId;
    return menuFromHubNav(nav, {
      ev: getEvent(eventId),
      native,
      media: ["streams", "recordings"].filter((id) => known && features.flags[`data:${id}`] === true),
      extras: modules,
    });
  });
  const menu = $derived(hubMenu?.items ?? modules.filter((m) => moduleAvailable(m.id, eventId) && !(authed && m.id === "login")));
  const startModule = $derived(authed ? "home" : "login");
  const active = $derived(modules.find((m) => m.id === (route.module || startModule)));

  $effect(() => {
    applyTheme(resolveTheme(settings.theme, settings.eventId));
    document.documentElement.lang = settings.lang;
    // Alle Größen sind in rem → skaliert die ganze Oberfläche mit.
    // System-Schriftgröße (Android) × eigene Einstellung der App.
    document.documentElement.style.fontSize = `${Math.round(systemFontScale() * (settings.fontScale || 1) * 100)}%`;
  });

  // Barrierefreiheit: Bei Seitenwechsel Fokus auf die Überschrift setzen und ansagen.
  let announcement = $state("");
  let firstRender = true;
  $effect(() => {
    const title = active ? t(active.title) : "";
    void route.params.join("/");
    const start = firstRender;
    firstRender = false;
    tick().then(() => {
      // Zurück in einer Liste: gleiche Stelle, Fokus auf dem Eintrag. Sonst: oben, Fokus auf der Überschrift.
      const restored = restoreScroll(location.hash);
      if (start) return;
      const h1 = document.querySelector<HTMLElement>("h1");
      if (!restored) h1?.focus({ preventScroll: true });
      announcement = h1?.textContent?.trim() || title;
    });
  });

  // Stammdaten der Veranstaltung (Logo, Metanav, Räume, Tracks) laden – offline aus dem Cache
  $effect(() => {
    const id = eventId;
    untrack(() => loadHubMeta(id).then(() => refreshMergedSchedule()));
  });

  // Freigeschaltete Funktionen des Hubs prüfen (Menü), sobald angemeldet
  $effect(() => {
    const id = eventId;
    if (!authed) return;
    untrack(() => void loadFeatures(getEvent(id), settings.lang));
  });

  // Läuft der Token bald ab?
  $effect(() => {
    void eventId;
    if (authed) untrack(() => void checkAccess());
  });
  const accessNote = $derived(authed && !access.dismissed && access.status !== "ok" && active?.id !== "login" && active?.id !== "settings");

  // Menü und Startseite des Hubs (für Menü und „Willkommen“)
  $effect(() => {
    const id = eventId;
    const lang = settings.lang;
    if (!authed) return;
    untrack(() => void loadHubSite(getEvent(id), lang));
  });

  // App kommt wieder in den Vordergrund (Android hält sie oft tagelang offen): Menü, Startseite
  // und Funktionen auffrischen. Die Ladefunktionen fragen den Hub nur, wenn ihr Stand alt ist.
  $effect(() => {
    const onVisible = () => {
      if (document.visibilityState !== "visible" || !loggedIn()) return;
      const ev = getEvent(settings.eventId);
      void loadHubSite(ev, settings.lang);
      void loadFeatures(ev, settings.lang);
      void checkAccess();
    };
    document.addEventListener("visibilitychange", onVisible);
    return () => document.removeEventListener("visibilitychange", onVisible);
  });

  // System-Hell/Dunkel-Wechsel beachten, wenn "auto" gewählt ist.
  $effect(() => {
    const mq = matchMedia("(prefers-color-scheme: light)");
    const onChange = () => settings.theme === "auto" && applyTheme(resolveTheme("auto", settings.eventId));
    mq.addEventListener("change", onChange);
    return () => mq.removeEventListener("change", onChange);
  });

  // Unbekannte Route, Web-Modul als Route oder Seite ohne Anmeldung → zur Startseite bzw. Anmeldung.
  $effect(() => {
    if ((route.module && (!active || active.kind !== "native")) || (!route.module && !active)) {
      untrack(() => navigate(startModule));
    }
  });
</script>

<a class="skip-link" href="#main" onclick={(e) => (e.preventDefault(), document.getElementById("main")?.focus())}>
  {t({ de: "Zum Inhalt springen", en: "Skip to content" })}
</a>

<Nav modules={menu} home={startModule} sections={hubMenu?.sections} fallbackTitle={active ? t(active.title) : ""} />

<p class="sr-only" aria-live="polite">{announcement}</p>

<main class="content" id="main" tabindex="-1">
  {#if unseenCrashes().length && active?.id !== "crash"}
    <div class="note crash" role="status">
      <span class="grow">{t({ de: "Es ist ein Fehler aufgetreten.", en: "An error occurred." })}</span>
      <a href={href("crash")}>{t({ de: "Bericht ansehen", en: "View report" })}</a>
      <button class="close" aria-label={t({ de: "Hinweis schließen", en: "Dismiss" })} onclick={markSeen}><Icon name="x-lg" /></button>
    </div>
  {/if}
  {#if accessNote}
    <div class="note" role="status">
      <span class="grow">
        {access.status === "expired"
          ? t({ de: "Dein Zugang zum Hub gilt nicht mehr.", en: "Your access to the Hub is no longer valid." })
          : t({
              de: `Dein Zugang zum Hub läuft am ${new Date(access.validUntil).toLocaleDateString("de", { day: "numeric", month: "long" })} ab.`,
              en: `Your access to the Hub expires on ${new Date(access.validUntil).toLocaleDateString("en-GB", { day: "numeric", month: "long" })}.`,
            })}
      </span>
      <a href={href("login", "renew")}>{t({ de: "Neu verbinden", en: "Reconnect" })}</a>
      <button class="close" aria-label={t({ de: "Hinweis schließen", en: "Dismiss" })} onclick={dismissAccess}><Icon name="x-lg" /></button>
    </div>
  {/if}
  {#if active && active.kind === "native"}
    {@const Page = active.component}
    {#key active.id}
      <!-- Fehler einer Seite reißen nicht die ganze App mit, sondern landen in den Fehlerberichten -->
      <svelte:boundary onerror={(e) => recordCrash("page", e)}>
        <Page params={route.params} />
        {#snippet failed(error, reset)}
          <div class="stack" role="alert">
            <h1 tabindex="-1">{t({ de: "Diese Seite ist abgestürzt", en: "This page crashed" })}</h1>
            <p class="muted mono">{error instanceof Error ? error.message : String(error)}</p>
            <div class="row">
              <Button icon="arrow-clockwise" onclick={reset}>{t({ de: "Erneut versuchen", en: "Try again" })}</Button>
              <Button variant="ghost" icon="bug" onclick={() => navigate("crash")}>{t({ de: "Fehlerbericht", en: "Error report" })}</Button>
              <Button variant="ghost" icon="house" onclick={() => navigate(startModule)}>{t({ de: "Startseite", en: "Home" })}</Button>
            </div>
          </div>
        {/snippet}
      </svelte:boundary>
    {/key}
  {:else}
    <p class="muted">{t({ de: "Seite nicht gefunden.", en: "Page not found." })}</p>
  {/if}
</main>

<ChangesPopup />
<LeaveDialog />

<style>
  .note {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    margin-bottom: var(--space-3);
    padding: var(--space-2) var(--space-3);
    background: var(--c-surface);
    border: 1px solid var(--c-warning);
    border-radius: var(--radius);
  }
  .crash {
    border-color: var(--c-danger);
  }
  .note a {
    min-height: 2.75rem;
    display: inline-flex;
    align-items: center;
  }
  .close {
    width: 2.75rem;
    height: 2.75rem;
    display: grid;
    place-items: center;
    background: none;
    border: none;
    color: var(--c-text);
    cursor: pointer;
  }
  .mono {
    font-family: var(--font-mono);
    overflow-wrap: anywhere;
  }
  .content {
    overflow-x: clip; /* nichts darf die Seite breiter machen als den Bildschirm */
    margin: 0 auto;
    padding: calc(var(--nav-height) + var(--space-4) + env(safe-area-inset-top)) var(--space-3)
      calc(var(--space-5) + env(safe-area-inset-bottom));
  }
  @media (min-width: 900px) and (pointer: fine) {
    .content {
      max-width: 960px;
      margin-left: 16.25rem;
      padding: calc(var(--nav-height) + var(--space-4)) var(--space-5) var(--space-5);
    }
  }
</style>
