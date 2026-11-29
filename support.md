---
title: Contact Positivity support
permalink: /support/
# The Supabase Edge Function that receives messages. Set this to your project's URL, e.g.
# https://abcdefghijklmnop.supabase.co/functions/v1/contact  (not a secret: it's a public endpoint).
contact_endpoint: "https://wvwalynrcruiybwolphs.supabase.co/functions/v1/contact"
---

# Contact us

Questions, problems with a purchase, privacy or data requests, or ideas: send us a message and we'll reply by email. If you have the app, you can also write to us from **Profile > Privacy & data > Contact us**.

<form id="contact-form" class="contact" novalidate>
  <label for="topic">Topic</label>
  <select id="topic" name="topic">
    <option value="general">Question</option>
    <option value="bug">Something's broken</option>
    <option value="billing">Billing or a purchase</option>
    <option value="privacy">Privacy or my data</option>
    <option value="feedback">Feedback</option>
  </select>

  <label for="message">Your message</label>
  <textarea id="message" name="message" rows="7" maxlength="5000" required placeholder="How can we help?"></textarea>

  <label for="replyTo">Your email (so we can reply)</label>
  <input id="replyTo" name="replyTo" type="email" autocomplete="email" required placeholder="you@example.com">

  <!-- Honeypot: hidden from people, tempting to bots. Leave empty. -->
  <div class="hp" aria-hidden="true">
    <label for="website">Website</label>
    <input id="website" name="website" type="text" tabindex="-1" autocomplete="off">
  </div>

  <button id="send" type="submit">Send message</button>
  <p id="status" role="status" aria-live="polite"></p>
</form>

<style>
  .contact { display: grid; gap: 0.5rem; max-width: 34rem; margin-top: 1rem; }
  .contact label { font-weight: 600; margin-top: 0.5rem; }
  .contact input, .contact select, .contact textarea {
    font: inherit; padding: 0.65rem 0.75rem; border: 1px solid #D9D2C5; border-radius: 12px;
    background: #FFFDF9; color: #3A3A38;
  }
  .contact textarea { resize: vertical; }
  .contact button {
    margin-top: 0.75rem; font: inherit; font-weight: 600; padding: 0.8rem 1rem; border: 0;
    border-radius: 999px; background: #3E8A5B; color: #FFFDF9; cursor: pointer;
  }
  .contact button[disabled] { opacity: 0.6; cursor: default; }
  .contact .hp { position: absolute; left: -10000px; width: 1px; height: 1px; overflow: hidden; }
  #status { min-height: 1.5em; }
  #status.ok { color: #3E8A5B; } #status.err { color: #BB5752; }
</style>

<script>
  (function () {
    var endpoint = {{ page.contact_endpoint | jsonify }};
    var form = document.getElementById('contact-form');
    var status = document.getElementById('status');
    var button = document.getElementById('send');
    var configured = endpoint.indexOf('REPLACE_WITH') !== 0;

    function show(text, kind) { status.textContent = text; status.className = kind || ''; }
    if (!configured) {
      button.disabled = true;
      show('The contact form is being set up. Please check back soon, or write to us from inside the app.', 'err');
      return;
    }

    form.addEventListener('submit', function (e) {
      e.preventDefault();
      var message = form.message.value.trim();
      var replyTo = form.replyTo.value.trim();
      if (!message) return show('Please write a message.', 'err');
      if (!replyTo || !form.replyTo.checkValidity()) return show('Please add a valid email so we can reply.', 'err');

      button.disabled = true;
      show('Sending…');
      fetch(endpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ message: message, replyTo: replyTo, topic: form.topic.value, website: form.website.value })
      })
        .then(function (r) { return r.json().catch(function () { return {}; }).then(function (body) { return { ok: r.ok, body: body }; }); })
        .then(function (res) {
          if (res.ok) {
            form.reset();
            show('Thanks for writing. We read every message and will reply by email.', 'ok');
          } else {
            show(res.body.error || 'Something went wrong. Please try again.', 'err');
          }
        })
        .catch(function () { show('Could not send. Check your connection and try again.', 'err'); })
        .then(function () { button.disabled = false; });
    });
  })();
</script>
