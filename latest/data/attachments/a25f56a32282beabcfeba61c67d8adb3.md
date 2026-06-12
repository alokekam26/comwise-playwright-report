# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: smoke/Inbox/otp/identified.spec.js >> @smoke Inbox - Identified conversations (OTP) >> @P1 INB_022 - Identity filter = Identified
- Location: tests/smoke/Inbox/otp/identified.spec.js:12:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('input[type="tel"][maxlength="15"]')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 10000ms
  - waiting for locator('input[type="tel"][maxlength="15"]')

```

```yaml
- banner:
  - img
  - heading "AI Business Automated — Testing" [level=1]
  - text: AI Assistant
  - button "Log in":
    - img
    - text: Log in
- img
- text: AI Assistant
- paragraph: Welcome to Automated Testing agent ! How can we help you today?
- text: 12:00 AM
- img
- text: AI Assistant
- button "Skip verification":
  - img
- paragraph: Enter your phone number — I'll send a one-time code via SMS.
- text: +
- textbox: "91"
- text: "|"
- textbox "9876543210"
- button "Send code" [disabled]
- button "Attach file":
  - img
- textbox "Type your message..."
- button [disabled]:
  - img
- paragraph: Press Enter to send. Our AI assistant is here to help 24/7.
```

# Test source

```ts
  193 |     return this.page.waitForResponse(
  194 |       (r) => /\/web-chat\/conversations$/.test(r.url()) && r.request().method() === 'POST',
  195 |       { timeout: 30_000 }
  196 |     );
  197 |   }
  198 | 
  199 |   // Poll sessionStorage for the conversation id an identified visitor resumed (or
  200 |   // created) on load. Returns the id, or null if none appeared within `timeout`
  201 |   // (e.g. a brand-new identity with no prior conversation). Used by the
  202 |   // conversation-isolation step so a stale open conversation can be resolved.
  203 |   async waitForResumedConversationId(timeout = 8_000, slug = env.chat.teamSlug) {
  204 |     try {
  205 |       await this.page.waitForFunction(
  206 |         (k) => !!window.sessionStorage.getItem(k),
  207 |         `conv_id_${slug}`,
  208 |         { timeout }
  209 |       );
  210 |     } catch (_) {
  211 |       return null;
  212 |     }
  213 |     return this.conversationId(slug);
  214 |   }
  215 | 
  216 |   // Drop the local conversation pointer so the NEXT navigation starts a fresh
  217 |   // conversation instead of rehydrating the (now-resolved) one. sessionStorage
  218 |   // persists across same-tab navigations, so this must be cleared explicitly.
  219 |   async clearConversationPointer(slug = env.chat.teamSlug) {
  220 |     await this.page.evaluate((k) => window.sessionStorage.removeItem(k), `conv_id_${slug}`);
  221 |   }
  222 | 
  223 |   // ── Messages / bubbles ─────────────────────────────────────────────────────
  224 |   outboundBubble(text) {
  225 |     return this.page.locator('div.justify-end').filter({ hasText: text });
  226 |   }
  227 | 
  228 |   get aiBubbles() {
  229 |     return this.page.locator('div.justify-start').filter({ hasText: 'AI Assistant' });
  230 |   }
  231 | 
  232 |   agentBubble(text) {
  233 |     return this.page.locator('div.justify-start').filter({ hasText: text });
  234 |   }
  235 | 
  236 |   bubbleWithText(text) {
  237 |     return this.page.getByText(text);
  238 |   }
  239 | 
  240 |   // Wait for the AI to reply by polling the AI-bubble count past its pre-send
  241 |   // value. Pass the count captured immediately before sending.
  242 |   async waitForAiReply(previousCount, timeout = 30_000) {
  243 |     await expect
  244 |       .poll(async () => this.aiBubbles.count(), { timeout })
  245 |       .toBeGreaterThan(previousCount);
  246 |   }
  247 | 
  248 |   // ── Suggested replies ───────────────────────────────────────────────────────
  249 |   suggestionChip(label) {
  250 |     return this.page.locator('button.rounded-full').filter({ hasText: label });
  251 |   }
  252 | 
  253 |   // ── File upload ──────────────────────────────────────────────────────────────
  254 |   // Accepts a path OR an in-memory descriptor { name, mimeType, buffer }.
  255 |   async attach(fileOrDescriptor) {
  256 |     await this.fileInput.setInputFiles(fileOrDescriptor);
  257 |   }
  258 | 
  259 |   stagedFileChip(fileName) {
  260 |     return this.page.getByText(fileName);
  261 |   }
  262 | 
  263 |   get removeStagedFileButton() {
  264 |     return this.page.getByTitle('Remove file');
  265 |   }
  266 | 
  267 |   async removeStagedFile() {
  268 |     await this.removeStagedFileButton.click();
  269 |   }
  270 | 
  271 |   get tooLargeMessage() {
  272 |     return this.page.getByText(/file is too large\. maximum size is 10 mb/i);
  273 |   }
  274 | 
  275 |   waitForUpload() {
  276 |     return this.page.waitForResponse(
  277 |       (r) =>
  278 |         /\/web-chat\/conversations\/[^/]+\/upload$/.test(r.url()) &&
  279 |         r.request().method() === 'POST',
  280 |       { timeout: 30_000 }
  281 |     );
  282 |   }
  283 | 
  284 |   // Customer image bubbles render an <img> inside a right-aligned bubble.
  285 |   get outboundImage() {
  286 |     return this.page.locator('div.justify-end img');
  287 |   }
  288 | 
  289 |   // ── Identification gate ───────────────────────────────────────────────────────
  290 |   // Open the gate without waiting for the AI trigger, via the header "Log in".
  291 |   async openLoginGate() {
  292 |     await this.loginCta.click();
> 293 |     await expect(this.gatePhoneInput).toBeVisible();
      |                                       ^ Error: expect(locator).toBeVisible() failed
  294 |   }
  295 | 
  296 |   async gateSendCode(phone) {
  297 |     await this.gatePhoneInput.fill(phone);
  298 |     const sendPromise = this.page
  299 |       .waitForResponse((r) => /\/web-chat\/otp\/send/.test(r.url()), { timeout: 30_000 })
  300 |       .catch(() => null);
  301 |     await this.gateSendCodeButton.click();
  302 |     return sendPromise;
  303 |   }
  304 | 
  305 |   async gateVerify(otp, name) {
  306 |     if (name !== undefined && (await this.gateNameInput.isVisible().catch(() => false))) {
  307 |       await this.gateNameInput.fill(name);
  308 |     }
  309 |     await this.gateOtpInput.fill(otp);
  310 |     const verifyPromise = this.page
  311 |       .waitForResponse((r) => /\/web-chat\/otp\/verify/.test(r.url()), { timeout: 30_000 })
  312 |       .catch(() => null);
  313 |     await this.gateVerifyButton.click();
  314 |     return verifyPromise;
  315 |   }
  316 | 
  317 |   async skipGate() {
  318 |     await this.gateSkipButton.click();
  319 |   }
  320 | 
  321 |   // Complete the inline OTP identification. The gate must already be at the
  322 |   // phone step (open it via openLoginGate(), or let a workflow/gated action
  323 |   // trigger it). In dev (APP_ENV=development) the backend skips SMS and returns
  324 |   // the code as `dev_otp` in the /otp/send response — which the UI auto-fills;
  325 |   // we also capture it from the response and fill it deterministically. New
  326 |   // customers must supply a name; returning customers skip that field.
  327 |   // Returns { code, sendStatus, verifyStatus }.
  328 |   async identifyViaOtp({ phone = '9876543210', name = 'QA Tester' } = {}) {
  329 |     await this.gatePhoneInput.waitFor({ state: 'visible', timeout: 15_000 });
  330 | 
  331 |     const sendPromise = this.page.waitForResponse(
  332 |       (r) => /\/web-chat\/otp\/send/.test(r.url()) && r.request().method() === 'POST',
  333 |       { timeout: 30_000 }
  334 |     );
  335 |     await this.gatePhoneInput.fill(phone);
  336 |     await this.gateSendCodeButton.click();
  337 |     const sendResp = await sendPromise;
  338 |     const sendBody = await sendResp.json().catch(() => ({}));
  339 |     const code = sendBody.dev_otp;
  340 |     expect(code, 'dev_otp must be returned by /otp/send in dev (APP_ENV=development)').toBeTruthy();
  341 | 
  342 |     // OTP step.
  343 |     await this.gateOtpInput.waitFor({ state: 'visible', timeout: 15_000 });
  344 |     await this.gateOtpInput.fill(code);
  345 |     // New-customer name capture (returning customers don't show this field).
  346 |     if (await this.gateNameInput.isVisible().catch(() => false)) {
  347 |       await this.gateNameInput.fill(name);
  348 |     }
  349 | 
  350 |     const verifyPromise = this.page.waitForResponse(
  351 |       (r) => /\/web-chat\/otp\/verify/.test(r.url()) && r.request().method() === 'POST',
  352 |       { timeout: 30_000 }
  353 |     );
  354 |     await this.gateVerifyButton.click();
  355 |     const verifyResp = await verifyPromise;
  356 |     // On success the gate closes.
  357 |     await expect(this.gatePhoneInput).toBeHidden({ timeout: 15_000 });
  358 | 
  359 |     return { code, sendStatus: sendResp.status(), verifyStatus: verifyResp.status() };
  360 |   }
  361 | 
  362 |   // A fresh, unique 10-digit Indian-style number per call to dodge the
  363 |   // per-phone OTP rate limit (5 / 15 min). Starts with 9 to look valid.
  364 |   randomPhone() {
  365 |     return '9' + String(Math.floor(100000000 + Math.random() * 900000000));
  366 |   }
  367 | 
  368 |   // ── Workflow execution ───────────────────────────────────────────────────────
  369 |   async exitWorkflow() {
  370 |     await this.exitWorkflowButton.click();
  371 |   }
  372 | 
  373 |   // Best-effort: if a guided workflow is in progress, exit it (so the
  374 |   // conversation can be cleanly resolved). No-op when no workflow is active.
  375 |   async exitWorkflowIfPresent() {
  376 |     if (await this.exitWorkflowButton.isVisible({ timeout: 2_000 }).catch(() => false)) {
  377 |       await this.exitWorkflowButton.click().catch(() => {});
  378 |       await this.workflowBanner.waitFor({ state: 'hidden', timeout: 10_000 }).catch(() => {});
  379 |     }
  380 |   }
  381 | 
  382 |   // From a shown resolve popup, take the "Initiate new chat" path: it requires a
  383 |   // star rating, then "Submit & start new chat" permanently closes the old
  384 |   // conversation and the app spins up a FRESH one in place (Chat.jsx
  385 |   // onPermanentlyClosed → handleCsatDone). Used for per-test conversation
  386 |   // isolation of the identified workflow tests.
  387 |   async initiateNewChatFromResolvePopup(rating = 5) {
  388 |     await expect(this.resolvePopupTitle).toBeVisible({ timeout: 20_000 });
  389 |     await this.initiateNewChatButton.click();
  390 |     // The rating modal ("Quick rating before we start fresh") — stars carry
  391 |     // aria-labels like "5 stars" (not the ★ glyph used by the legacy CSAT).
  392 |     const starName = rating === 1 ? '1 star' : `${rating} stars`;
  393 |     await this.page.getByRole('button', { name: starName }).click();
```