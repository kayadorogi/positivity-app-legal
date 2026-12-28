---
title: Get Positivity
permalink: /get/
---

<!--
  Share and invite links from the app open this page: /get/?ref=CODE
  Gift links open it as /get/#gift=CODE. The gift code stays after the #, so the browser never
  sends it to the server.
  After the app is live, put its App Store ID (the number in its apps.apple.com URL) in
  APP_STORE_ID below. To also show Safari's install banner, add this line to the page head:
  <meta name="apple-itunes-app" content="app-id=APP_STORE_ID">
-->

<div id="get" style="max-width:28rem;margin:0 auto;text-align:center">
  <h1 style="margin-bottom:0.25rem">Positivity</h1>
  <p style="margin-top:0">Save one good thing a day, and watch a small garden grow.</p>

  <p id="store-link" style="display:none;margin:1.5rem 0">
    <a id="store-a" href="#" style="display:inline-block;padding:0.75rem 1.5rem;border-radius:999px;background:#3E8A5B;color:#fff;text-decoration:none;font-weight:600">Download on the App Store</a>
  </p>
  <p id="store-soon" style="margin:1.5rem 0"><strong>Coming soon to the App Store for iPhone.</strong></p>

  <div id="gift-box" style="display:none;margin:1.5rem 0;padding:1rem;border-radius:12px;background:#F3EEE4">
    <p style="margin:0 0 0.5rem"><strong>A friend sent you Positivity Plus.</strong></p>
    <p style="margin:0 0 0.75rem">If you have the app, open your gift:</p>
    <a id="gift-open" href="#" style="display:inline-block;padding:0.6rem 1.25rem;border-radius:999px;background:#3E8A5B;color:#fff;text-decoration:none;font-weight:600">Open in Positivity</a>
    <p style="margin:1rem 0 0.25rem">Or enter this code in the app (Plus, then "Have a gift code?"):</p>
    <p style="margin:0;font-size:1.5rem;font-weight:700;letter-spacing:0.1em" id="gift-code"></p>
    <button id="gift-copy" type="button" style="margin-top:0.75rem;padding:0.4rem 1rem;border-radius:999px;border:1px solid #3E8A5B;background:transparent;color:#3E8A5B;font-weight:600;cursor:pointer">Copy code</button>
  </div>

  <div id="ref-box" style="display:none;margin:1.5rem 0;padding:1rem;border-radius:12px;background:#F3EEE4">
    <p style="margin:0 0 0.5rem">A friend invited you. Enter this code when you sign up:</p>
    <p style="margin:0;font-size:1.5rem;font-weight:700;letter-spacing:0.1em" id="ref-code"></p>
    <button id="copy" type="button" style="margin-top:0.75rem;padding:0.4rem 1rem;border-radius:999px;border:1px solid #3E8A5B;background:transparent;color:#3E8A5B;font-weight:600;cursor:pointer">Copy code</button>
  </div>

  <p style="font-size:0.9rem"><a href="https://positivitywins.app/privacy">Privacy</a> · <a href="https://positivitywins.app/terms">Terms</a> · <a href="https://positivitywins.app/support">Support</a></p>
</div>

<script>
  (function () {
    var APP_STORE_ID = ''; // e.g. '6712345678' once the App Store Connect record exists
    if (APP_STORE_ID) {
      document.getElementById('store-a').href = 'https://apps.apple.com/app/id' + APP_STORE_ID;
      document.getElementById('store-link').style.display = '';
      document.getElementById('store-soon').style.display = 'none';
    }
    // Gift codes: 8 characters, no 0/O/1/I (same rule as the app).
    var gift = (new URLSearchParams(location.hash.slice(1)).get('gift') || '').toUpperCase().replace(/[^A-Z0-9]/g, '');
    if (/^[A-HJ-NP-Z2-9]{8}$/.test(gift)) {
      document.getElementById('gift-code').textContent = gift;
      document.getElementById('gift-open').href = 'positivity://redeem?code=' + gift;
      document.getElementById('gift-box').style.display = '';
      document.getElementById('gift-copy').addEventListener('click', function () {
        var btn = this;
        if (navigator.clipboard) navigator.clipboard.writeText(gift).then(function () { btn.textContent = 'Copied'; });
      });
    }

    var ref = new URLSearchParams(location.search).get('ref') || '';
    ref = ref.toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 16);
    if (ref) {
      document.getElementById('ref-code').textContent = ref;
      document.getElementById('ref-box').style.display = '';
      document.getElementById('copy').addEventListener('click', function () {
        var btn = this;
        if (navigator.clipboard) navigator.clipboard.writeText(ref).then(function () { btn.textContent = 'Copied'; });
      });
    }
  })();
</script>
