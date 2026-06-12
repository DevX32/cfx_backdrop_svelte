# cfx_backdrop_svelte

Using backdrop-filter in FiveM with Svelte

There is an issue when using CSS backdrop-filter in FiveM NUI. Instead of properly blurring the content behind the element, it may render a black background or visual artifacts. This happens due to limitations in FiveM's embedded Chromium (CEF) renderer and its handling of transparency and compositing.

As a workaround, consider using semi-transparent backgrounds, custom blur images, or a glassmorphism-style design without relying on backdrop-filter.
