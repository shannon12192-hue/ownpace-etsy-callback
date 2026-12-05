[index.html](https://github.com/user-attachments/files/35924295/index.html)
# ownpace-etsy-callback<!DOCTYPE html>
<html lang="en-AU">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<meta name="referrer" content="no-referrer">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; connect-src 'none'; img-src 'none'; form-action 'none'; base-uri 'none'">
<title>Own Pace · Etsy sign-in</title>
<style>
  :root {
    --cream: #FBF6EF;
    --oat: #EFE6D6;
    --stone: #CDC3B1;
    --charcoal: #3E3A36;
    --olive: #79825E;
    --clay: #C0836B;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    background: var(--cream);
    color: var(--charcoal);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Nunito Sans", Roboto, sans-serif;
    font-size: 1.125rem;
    line-height: 1.6;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 12vh 1.25rem 3rem;
  }
  main { max-width: 36rem; width: 100%; }
  .brand {
    font-family: Georgia, "Fraunces", serif;
    font-size: 1rem;
    letter-spacing: 0.04em;
    color: var(--olive);
    margin: 0 0 1.5rem;
  }
  h1 {
    font-family: Georgia, "Fraunces", serif;
    font-weight: 600;
    font-size: 1.9rem;
    line-height: 1.25;
    margin: 0 0 1rem;
  }
  p { margin: 0 0 1rem; }
  .small { font-size: 0.95rem; }
  .command {
    background: #fff;
    border: 1px solid var(--stone);
    border-radius: 10px;
    padding: 1rem;
    margin: 1.5rem 0 0.75rem;
    font-family: ui-monospace, "SF Mono", Menlo, monospace;
    font-size: 0.85rem;
    line-height: 1.5;
    word-break: break-all;
    user-select: all;
  }
  button {
    font: inherit;
    font-size: 1rem;
    font-weight: 700;
    color: #fff;
    background: var(--charcoal);
    border: 0;
    border-radius: 999px;
    padding: 0.7rem 1.6rem;
    cursor: pointer;
  }
  button:hover { background: #2b2825; }
  button:focus-visible { outline: 3px solid var(--clay); outline-offset: 3px; }
  .status { min-height: 1.6em; margin: 0.75rem 0 1.5rem; color: var(--olive); font-weight: 700; }
  .message {
    background: var(--oat);
    border-radius: 10px;
    padding: 0.75rem 1rem;
    margin: 0 0 1rem;
  }
  [hidden] { display: none !important; }
</style>
</head>
<body>
<main>
  <p class="brand">Own Pace</p>

  <section id="idle">
    <h1>Own Pace shop tools</h1>
    <p>This page is where Etsy sends you back after you approve access to the Own Pace shop. On its own there's nothing to do here.</p>
  </section>

  <section id="ok" hidden>
    <h1>Etsy has approved access</h1>
    <p>Copy this line, paste it into Terminal on your Mac and press Return. That finishes connecting Claude to the shop.</p>
    <div class="command" id="command"></div>
    <button type="button" id="copy">Copy the line</button>
    <p class="status" id="status" role="status" aria-live="polite"></p>
    <p class="small">The code only works once, and it runs out 15 minutes after you started signing in. If it's too late, ask Claude to start the sign-in again.</p>
    <p class="small">This page keeps the code on screen and sends it nowhere. It also needs a key that only exists on your Mac, so the code is useless to anyone else.</p>
  </section>

  <section id="refused" hidden>
    <h1>Etsy didn't give access</h1>
    <p>Nothing has changed in the shop. Etsy sent back this message:</p>
    <p class="message" id="reason"></p>
    <p>You can ask Claude to start the sign-in again.</p>
  </section>

  <section id="odd" hidden>
    <h1>This link doesn't look right</h1>
    <p>The address has characters that an Etsy sign-in code never contains, so this page won't turn it into a command. Ask Claude to start the sign-in again from Terminal.</p>
  </section>
</main>

<script>
(function () {
  var params = new URLSearchParams(window.location.search);
  var code = params.get('code');
  var state = params.get('state');
  var error = params.get('error');
  var safe = /^[A-Za-z0-9._~-]{8,512}$/;

  // Take the code out of the address bar and the browser history.
  if (window.location.search) {
    history.replaceState(null, '', window.location.pathname);
  }

  function show(id) {
    document.getElementById('idle').hidden = true;
    document.getElementById(id).hidden = false;
  }

  if (error) {
    var reason = params.get('error_description') || error;
    document.getElementById('reason').textContent = reason.slice(0, 300);
    show('refused');
    return;
  }

  if (!code && !state) return;

  if (!code || !state || !safe.test(code) || !safe.test(state)) {
    show('odd');
    return;
  }

  var line = "etsyctl oauth complete --state '" + state + "' --code '" + code + "'";
  document.getElementById('command').textContent = line;
  show('ok');

  var status = document.getElementById('status');
  document.getElementById('copy').addEventListener('click', function () {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(line).then(function () {
        status.textContent = 'Copied. Now paste it into Terminal.';
      }, function () {
        status.textContent = 'Copying didn’t work. Select the line above and copy it by hand.';
      });
    } else {
      status.textContent = 'Copying didn’t work. Select the line above and copy it by hand.';
    }
  });
})();
</script>
</body>
</html>
