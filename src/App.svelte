<script>
  // ── Stores ──────────────────────────────────────────────
  import { margin, mobile } from "./store";

  // ── Section Components ──────────────────────────────────
  import Logo               from "./Components/new/Logo.svelte";
  import Title              from "./Components/new/Title.svelte";
  import Intro              from "./Components/new/Intro.svelte";
  import NetworkScroll      from "./Components/new/NetworkScroll.svelte";
  import ActivationFunctions from "./Components/new/ActivationFunctions.svelte";
  import BackProp           from "./Components/new/BackProp.svelte";
  import VizNet             from "./Components/new/VizNet.svelte";
  import OtherArchitectures from "./Components/new/OtherArchitectures.svelte";
  import Resources          from "./Components/new/Resources.svelte";
  // import OtherArticles   from "./Components/new/OtherArticles.svelte"; // 🚧 Coming soon

  // ── Constants ───────────────────────────────────────────
  const MOBILE_BREAKPOINT = 950;

  const DESKTOP_MARGIN = { top: 20, bottom: 18, left: 95, right: 30 };
  const MOBILE_MARGIN  = { top: 20, bottom: 18, left: 60, right: 30 };

  // ── Responsive Handler ──────────────────────────────────
  /**
   * Checks the current window width and updates the global
   * `mobile` flag and `margin` values accordingly.
   * Called on load and on every window resize.
   */
  function handleResize() {
    try {
      const isMobile = window.innerWidth <= MOBILE_BREAKPOINT;
      $mobile = isMobile;
      $margin = isMobile ? MOBILE_MARGIN : DESKTOP_MARGIN;
    } catch (error) {
      console.error("[handleResize] Failed to update layout state:", error);
    }
  }

  // Run once on initial load
  handleResize();
</script>

<!-- Listen for window resize events -->
<svelte:window on:resize={handleResize} />

<!-- ── Page Sections (in order) ───────────────────────── -->
<!-- <Logo />               Branding / site logo            -->
<Title />              <!-- Hero headline                   -->
<Intro />              <!-- Introduction paragraph          -->
<NetworkScroll />      <!-- Scrollable network demo         -->
<ActivationFunctions/> <!-- Activation function explainer  -->
<BackProp />           <!-- Backpropagation explainer       -->
<VizNet />             <!-- Interactive network visualizer  -->
<OtherArchitectures /> <!-- CNN, RNN, etc.                  -->
<Resources />          <!-- Further reading & links         -->