---
layout: post
date: 2026-12-17 12:00:00-0400
inline: true
related_posts: false
---
<style>
html, body { overflow-x: hidden !important; max-width: 100vw !important; }
/* LinkedIn renders this embed light or dark itself, inside the iframe.
   Which one varies by browser (dark in Safari, light in Brave on the
   same device) and we can't drive it from here. So keep the chrome on
   the site's own theme tokens: the frame always matches the page. */
#news-card-wrapper-11 {
  border: 1px solid var(--global-divider-color, #333);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
html[data-theme="dark"] #news-card-wrapper-11 {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
}
/* LinkedIn only renders the embed dark in WebKit. Everywhere else the
   .li-invert class is set and we flip the frame ourselves, then undo the
   flip over the photo and the media so they keep their real colours.
   The windows are in iframe px: the iframe always lays out at IFRAME_W
   regardless of screen size, so they do not move. */
html[data-theme="dark"] #news-card-wrapper-11.li-invert iframe {
  filter: invert(1) hue-rotate(180deg);
}
html[data-theme="dark"] #news-card-wrapper-11.li-invert .li-ring {
  box-shadow: 0 0 0 1px #000, inset 0 0 0 1px #000;
}
html[data-theme="dark"] #news-card-wrapper-11.li-invert .li-keep {
  -webkit-backdrop-filter: invert(1) hue-rotate(180deg);
  backdrop-filter: invert(1) hue-rotate(180deg);
}</style>
<div id="news-card-wrapper-11" style="width: 100%; max-width: 548px; margin: 2rem auto; background: transparent; overflow: hidden; border-radius: 8px; box-sizing: border-box; clear: both;"></div>
<script>
(function() {
  const wrapper = document.getElementById('news-card-wrapper-11');
  const container = document.createElement('div');
  container.style.position = 'relative';
  container.style.overflow = 'hidden';
  wrapper.appendChild(container);
  const iframe = document.createElement('iframe');
  iframe.src = "https://www.linkedin.com/embed/feed/update/urn:li:activity:7539382995816923136";
  iframe.setAttribute('scrolling', 'no');
  iframe.style.width = "552px";
  iframe.style.height = "800px";
  iframe.style.border = "none";
  iframe.style.display = "block";
  iframe.style.position = "absolute";
  iframe.style.top = "0";
  iframe.style.left = "0";
  iframe.style.transformOrigin = "top left";
  container.appendChild(iframe);
  // Un-inverted windows, in iframe px at the IFRAME_W layout width.
  // "in" shrinks a window so it holds the glyph and not the card
  // behind it, which would otherwise come back as a white box.
  // "ring" paints a 1px black frame over the media edge. The window and
  // the image never land on exactly the same pixel, and the leftover
  // sliver shows as a hairline; black is the inverted card, so it hides.
  const KEEP = [
    { l: 0, t: 183, w: 552, h: 275, ring: true },   // link-preview media
    { l: 17, t: 13, w: 48, h: 48, round: true },   // author avatar
    { l: 424, t: 117, w: 19, h: 19, round: true, in: 3 },   // emoji
    { l: 17, t: 138, w: 16, h: 19, round: true, in: 3 },   // emoji
    { l: 17, t: 159, w: 19, h: 19, round: true, in: 3 },   // emoji
    { l: 17, t: 533, w: 16, h: 16, round: true },   // reaction badge
    { l: 33, t: 533, w: 16, h: 16, round: true },   // reaction badge
    { l: 49, t: 533, w: 16, h: 16, round: true }   // reaction badge
  ];
  const shield = document.createElement("div");
  shield.style.cssText = "position:absolute;top:0;left:0;pointer-events:none;transform-origin:top left";
  KEEP.forEach(function (k) {
    const i = k.in || 0;
    const d = document.createElement("div");
    d.className = k.ring ? "li-keep li-ring" : "li-keep";
    d.style.cssText = "position:absolute;left:" + (k.l + i) + "px;top:" + (k.t + i) + "px;width:" + (k.w - 2 * i) + "px;height:" + (k.h - 2 * i) + "px" + (k.round ? ";border-radius:50%" : "");
    shield.appendChild(d);
  });
  container.appendChild(shield);
  const IFRAME_W = 552;
  const IFRAME_H = 800;
  const DESKTOP_CROP_H = 611;
  const RIGHT_TRIM_PX = 4;

  const ua = navigator.userAgent;
  const isIOS = /iPad|iPhone|iPod/.test(ua) && !window.MSStream;
  // Every browser on iOS is WebKit (Apple requires it), so Firefox and
  // Chrome there lay out exactly like Safari and need the same ratio.
  const isIOSWebKit = isIOS;

  // Every iOS browser is WebKit, and so is desktop Safari. LinkedIn already
  // serves those a dark card, so only the rest get the flip.
  const isWebKit = /AppleWebKit/.test(ua) && !/Chrome|Chromium|Edg\//.test(ua);
  if (!isWebKit) { wrapper.classList.add("li-invert"); }

  const MOBILE_CROP_RATIO = isIOSWebKit ? 0.90 : 0.764;

  function adjust11() {
    const ww = wrapper.clientWidth;
    if (window.innerWidth > 600) {
      iframe.style.transform = "none";
      shield.style.transform = "none";
      container.style.width = (IFRAME_W - RIGHT_TRIM_PX) + "px";
      container.style.height = IFRAME_H + "px";
      container.style.left = "0px";
      wrapper.style.height = DESKTOP_CROP_H + "px";
    } else {
      const scale = ww / (IFRAME_W - RIGHT_TRIM_PX);
      const scaledFullH = Math.round(IFRAME_H * scale);
      const scaledCropH = Math.round(IFRAME_H * MOBILE_CROP_RATIO * scale);
      iframe.style.transform = "scale(" + scale + ")";
      shield.style.transform = "scale(" + scale + ")";
      container.style.width = ww + "px";
      container.style.height = scaledFullH + "px";
      container.style.left = "0";
      wrapper.style.height = scaledCropH + "px";
    }
  }
  window.addEventListener('load', adjust11);
  window.addEventListener('resize', adjust11);
  adjust11();
})();
</script>