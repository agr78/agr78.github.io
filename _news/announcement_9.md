---
layout: post
date: 2026-07-09 12:00:00-0400
inline: true
related_posts: false
---
<style>
html, body { overflow-x: hidden !important; max-width: 100vw !important; }
/* LinkedIn renders this embed light or dark itself, inside the iframe.
   Which one varies by browser (dark in Safari, light in Brave on the
   same device) and we can't drive it from here. So keep the chrome on
   the site's own theme tokens: the frame always matches the page. */
#news-card-wrapper-9 {
  border: 1px solid var(--global-divider-color, #333);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
html[data-theme="dark"] #news-card-wrapper-9 {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
}
/* Dark mode outside WebKit (LinkedIn serves WebKit a dark card itself).
   When .li-dark is set the base frame is inverted, and a second copy of
   the frame is laid on top, clipped to the photo, media, emoji and
   reaction badges so they keep their real colours. Only filter and
   clip-path are used, no backdrop-filter. A blocked frame leaves both
   copies empty, so the card degrades to a plain dark box. */
#news-card-wrapper-9 .li-top { display: none; }
html[data-theme="dark"] #news-card-wrapper-9.li-dark .li-base {
  filter: invert(1) hue-rotate(180deg);
}
html[data-theme="dark"] #news-card-wrapper-9.li-dark .li-top {
  display: block;
}
html[data-theme="dark"] #news-card-wrapper-9.li-dark .li-ring {
  box-shadow: 0 0 0 1px #000, inset 0 0 0 1px #000;
}
</style>
<div id="news-card-wrapper-9" style="width: 100%; max-width: 548px; margin: 2rem auto; background: transparent; overflow: hidden; border-radius: 8px; box-sizing: border-box; clear: both;"></div>
<script>
(function() {
  const wrapper = document.getElementById('news-card-wrapper-9');
  const container = document.createElement('div');
  container.style.position = 'relative';
  container.style.overflow = 'hidden';
  wrapper.appendChild(container);
  const iframe = document.createElement('iframe');
  iframe.src = "https://www.linkedin.com/embed/feed/update/urn:li:share:7480949423028719616";
  iframe.setAttribute('scrolling', 'no');
  iframe.style.width = "504px";
  iframe.style.height = "620px";
  iframe.style.border = "none";
  iframe.style.display = "block";
  iframe.style.position = "absolute";
  iframe.style.top = "0";
  iframe.style.left = "0";
  iframe.style.transformOrigin = "top left";
  container.appendChild(iframe);
  iframe.className = "li-base";

  // Regions that keep their real colours, in iframe px at the IFRAME_W layout
  // width. The frame always lays out at that width (it is scaled, never
  // reflowed), so these do not move between screens. "in" shrinks a window
  // to the glyph so the card behind it does not come back as a white box.
  const KEEP = [
    { l: 0, t: 204, w: 504, h: 112 },   // link-preview media
    { l: 17, t: 13, w: 48, h: 48, round: true },   // author avatar
    { l: 17, t: 159, w: 19, h: 19, round: true, in: 3 },   // emoji
    { l: 17, t: 180, w: 18, h: 19, round: true, in: 3 },   // emoji
    { l: 17, t: 391, w: 16, h: 16, round: true },   // reaction badge
    { l: 33, t: 391, w: 16, h: 16, round: true },   // reaction badge
    { l: 49, t: 391, w: 16, h: 16, round: true }   // reaction badge
  ];
  const clip = KEEP.map(function (k) {
    const i = k.in || 0, l = k.l + i, t = k.t + i, w = k.w - 2 * i, h = k.h - 2 * i;
    if (!k.round) { return "M" + l + " " + t + "h" + w + "v" + h + "h" + (-w) + "z"; }
    const r = Math.min(w, h) / 2, cx = l + w / 2, cy = t + h / 2;
    return "M" + (cx - r) + " " + cy + "a" + r + " " + r + " 0 1 0 " + (2 * r) + " 0a" + r + " " + r + " 0 1 0 " + (-2 * r) + " 0z";
  }).join(" ");

  // Second copy of the frame, shown only in dark mode, clipped to KEEP.
  const top = document.createElement("iframe");
  top.className = "li-top";
  top.setAttribute("scrolling", "no");
  top.style.cssText = "position:absolute;top:0;left:0;border:none;pointer-events:none;transform-origin:top left;width:" + iframe.style.width + ";height:" + iframe.style.height + ";clip-path:path('" + clip + "')";
  container.appendChild(top);

  // A 1px black frame over the media edge: the window and the image never
  // land on exactly the same pixel, and black is the inverted card.
  const shield = document.createElement("div");
  shield.style.cssText = "position:absolute;top:0;left:0;pointer-events:none;transform-origin:top left";
  const ring = document.createElement("div");
  ring.className = "li-ring";
  ring.style.cssText = "position:absolute;left:" + KEEP[0].l + "px;top:" + KEEP[0].t + "px;width:" + KEEP[0].w + "px;height:" + KEEP[0].h + "px";
  shield.appendChild(ring);
  container.appendChild(shield);

  // LinkedIn darkens the card itself only in Safari (macOS and iOS). On the
  // same iPhone, Firefox, Chrome and Brave get the light card, so step aside
  // for Safari proper and run everywhere else. Brave on iOS reports a UA
  // identical to Safari's, hence the navigator.brave check. The top frame
  // only gets a src the first time dark mode is active, so light-mode and
  // Safari visitors load one frame.
  const liUA = navigator.userAgent;
  const liSafari = /Safari\//.test(liUA) && /AppleWebKit/.test(liUA) &&
    !/Chrome|Chromium|CriOS|FxiOS|EdgiOS|OPiOS|OPR\/|Edg\/|Brave/i.test(liUA) && !navigator.brave;
  // iOS re-flows the embed at the phone's width instead of IFRAME_W, so the
  // text wraps differently and fixed windows cannot line up. Skip it: Safari
  // there is dark already, the others keep the plain light card.
  const liIOS = /iPad|iPhone|iPod/.test(liUA) || (navigator.platform === "MacIntel" && navigator.maxTouchPoints > 1);
  function syncDark() {
    const dark = document.documentElement.getAttribute("data-theme") === "dark";
    if (dark && !liSafari && !liIOS) {
      wrapper.classList.add("li-dark");
      if (!top.getAttribute("src")) { top.src = iframe.src; }
    } else {
      wrapper.classList.remove("li-dark");
    }
  }
  syncDark();
  new MutationObserver(syncDark).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
  const IFRAME_W = 504;
  const IFRAME_H = 620; // was 493: too short for iOS to lay the card out in full
  const RIGHT_TRIM_PX = 4;
  const DESKTOP_TARGET_W = 548; // matches card 8's rendered width
  // Card height in iframe px. Absolute rather than a ratio of IFRAME_H so
  // the frame can be made taller without moving the crop.
  const DESKTOP_CONTENT_H = 468;
  const ua = navigator.userAgent;
  const isIOS = /iPad|iPhone|iPod/.test(ua) && !window.MSStream;
  // Every browser on iOS is WebKit (Apple requires it), so Firefox and
  // Chrome there lay out exactly like Safari and need the same ratio.
  const isIOSWebKit = isIOS;
  // iOS lays the card out ~18% taller, in line with cards 7, 8 and 10.
  const MOBILE_CONTENT_H = isIOSWebKit ? 552 : 483;
  function adjust9() {
    const ww = wrapper.clientWidth;
    if (window.innerWidth > 600) {
      const scale = DESKTOP_TARGET_W / (IFRAME_W - RIGHT_TRIM_PX);
      const scaledFullH = Math.round(IFRAME_H * scale);
      const scaledCropH = Math.round(DESKTOP_CONTENT_H * scale);
      iframe.style.transform = "scale(" + scale + ")";
      top.style.transform = "scale(" + scale + ")";
      shield.style.transform = "scale(" + scale + ")";
      container.style.width = DESKTOP_TARGET_W + "px";
      container.style.height = scaledFullH + "px";
      container.style.left = "0px";
      wrapper.style.height = scaledCropH + "px";
    } else {
      const scale = ww / (IFRAME_W - RIGHT_TRIM_PX);
      const scaledFullH = Math.round(IFRAME_H * scale);
      const scaledCropH = Math.round(MOBILE_CONTENT_H * scale);
      iframe.style.transform = "scale(" + scale + ")";
      top.style.transform = "scale(" + scale + ")";
      shield.style.transform = "scale(" + scale + ")";
      container.style.width = ww + "px";
      container.style.height = scaledFullH + "px";
      container.style.left = "0";
      wrapper.style.height = scaledCropH + "px";
    }
  }
  window.addEventListener('load', adjust9);
  window.addEventListener('resize', adjust9);
  adjust9();
})();
</script>