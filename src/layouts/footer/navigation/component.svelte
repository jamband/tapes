<script lang="ts">
  import { resolve } from "$app/paths";
</script>

<nav class="nav" aria-label="Footer navigation">
  <div class="links">
    <a class="link" href={resolve("/about")}>About</a>
    <a class="link" href={resolve("/contact")}>Contact</a>
    <a
      class="link"
      href="https://github.com/jamband/tapes"
      target="_blank"
      rel="noreferrer"
    >
      GitHub
    </a>
  </div>
</nav>

<style>
  @import "./component.css";
</style>
