# Playwright Senior Automation Interview Questions (Scenario-focused)

This set is ordered from low to high difficulty. All mid and high items include a scenario. Each question includes follow-up questions and answers.

## Level 1 - Fundamentals (Low)

1) Question: What is Playwright?
   Answer: Playwright is a cross-browser end-to-end testing framework from Microsoft. It supports Chromium, Firefox, and WebKit with a single API and provides auto-waiting, resilient locators, tracing, and network control.
   Follow-up questions and answers:
   - Q: What kinds of tests can Playwright run?
     A: End-to-end tests, API tests, component tests, and hybrid workflows that combine UI and API setup.
   - Q: Why is auto-waiting useful?
     A: It reduces flakiness by waiting for actionability and expected states before performing actions.

2) Question: Basic JS: What is the difference between == and ===?
   Answer: == allows type coercion (e.g., "1" == 1 is true) while === is strict equality and compares both value and type.
   Follow-up questions and answers:
   - Q: Which should you prefer in tests?
     A: Prefer === to avoid silent coercion and hidden bugs.
   - Q: Give a test-related pitfall with ==.
     A: Form values are strings, so "0" == 0 is true and can mask input errors.

3) Question: How do you launch a browser in Playwright? How do you use channel?
   Answer: Use browserType.launch() and pass the channel option when you need a specific browser binary.
   Example:
   ```
   const browser = await chromium.launch({ headless: true });
   const browser = await chromium.launch({ channel: "chrome" });
   ```
   Follow-up questions and answers:
   - Q: When would you use channel?
     A: To align with a specific Chrome or Edge version used in production.
   - Q: What is the difference between launch and launchPersistentContext?
     A: launch creates a browser instance, and you add contexts; launchPersistentContext creates a single persistent context backed by disk.

4) Question: Preferable locator types in order?
   Answer: Prefer user-facing, stable locators: getByRole (with name) > getByLabel > getByPlaceholder > getByText > getByAltText > getByTitle > getByTestId. Use CSS or XPath only when necessary.
   Follow-up questions and answers:
   - Q: Why avoid CSS/XPath when possible?
     A: They often couple tests to layout or implementation details, which changes frequently.
   - Q: When is getByTestId acceptable?
     A: When no accessible role or label is available and you control test-only attributes.

5) Question: How do you handle dropdowns with <select> and <option>?
   Answer: Use selectOption() by value, label, or index. It also supports multi-select by passing an array.
   Example:
   ```
   await page.locator("#country").selectOption("us");
   await page.locator("#roles").selectOption(["admin", "editor"]);
   ```
   Follow-up questions and answers:
   - Q: How do you verify the selection?
     A: Use toHaveValue() or evaluate the selectedOptions in the DOM.
   - Q: How do you handle a custom dropdown that is not a <select>?
     A: Treat it like a menu: click to open, then click a role-based option.

6) Question: What reporter types does Playwright support?
   Answer: Built-in reporters include list, line, dot, json, junit, html, blob, and github. You can also write a custom reporter.
   Follow-up questions and answers:
   - Q: Which reporter is best for CI?
     A: junit for CI systems that ingest XML, and html for local debugging.
   - Q: What is blob reporter used for?
     A: It produces trace data suitable for merging and later analysis.

7) Question: What are Page Object Models (POMs)?
   Answer: A design pattern that encapsulates page locators and actions into classes or modules to improve test readability and reuse.
   Follow-up questions and answers:
   - Q: When can POMs be overkill?
     A: For small, single-use flows where the abstraction adds more complexity than value.
   - Q: What is a common POM anti-pattern?
     A: Hiding assertions inside POMs, which reduces test clarity.

8) Question: What is storageState?
   Answer: A way to persist and reuse authentication state (cookies, localStorage) across tests using context.storageState() and newContext({ storageState }).
   Follow-up questions and answers:
   - Q: When should you avoid storageState?
     A: When tests validate the login flow itself or when state can become stale.
   - Q: How do you keep it secure?
     A: Store it in a secure CI artifact and avoid committing real credentials.

9) Question: How do you execute a JS snippet in the browser context?
   Answer: Use page.evaluate() or locator.evaluate() to run code in the page context.
   Example:
   ```
   const userId = await page.evaluate(() => window.app.userId);
   ```
   Follow-up questions and answers:
   - Q: When would you prefer locator.evaluate?
     A: When you need element-specific logic and avoid querying the DOM twice.
   - Q: What should you avoid in evaluate?
     A: Passing complex objects or secrets that you would not expose to the browser.

## Level 2 - Intermediate (Scenario-based)

10) Scenario: A country dropdown drives a state dropdown via an API call.
    Question: How do you handle a dropdown that dynamically loads options based on a previous selection?
    Answer: Select the parent option, wait for the child options to render, then select the child option.
    Example:
    ```
    await page.locator("#country").selectOption("us");
    await page.locator("#state option:not([value=''])").first().waitFor();
    await page.locator("#state").selectOption("ca");
    ```
    Follow-up questions and answers:
    - Q: How do you avoid fixed timeouts here?
      A: Wait for option elements or for a network response via page.waitForResponse().
    - Q: How do you handle a child dropdown that is a custom component?
      A: Use role or text locators and wait for the listbox to appear.

11) Scenario: A feature requires a user signature on a canvas and saves it.
    Question: How would you test the signature feature, validate it was performed, and capture screenshots?
    Answer: Use mouse actions to draw on the canvas, then verify the canvas data URL changed from blank, and capture a locator screenshot.
    Example:
    ```
    const canvas = page.locator("canvas#signature");
    const box = await canvas.boundingBox();
    await page.mouse.move(box.x + 10, box.y + 10);
    await page.mouse.down();
    await page.mouse.move(box.x + 80, box.y + 40);
    await page.mouse.up();

    const dataUrl = await canvas.evaluate(c => c.toDataURL());
    expect(dataUrl).not.toContain("data:image/png;base64,iVBOR");
    await canvas.screenshot({ path: "signature.png" });
    ```
    Follow-up questions and answers:
    - Q: What if the app stores the signature server-side?
      A: Intercept the request and assert the payload includes a non-empty signature.
    - Q: How do you ensure the canvas is ready?
      A: Wait for the canvas to be visible and have a stable bounding box.

12) Scenario: A critical checkout flow must remain the primary assertion, but UX wants additional UI text verification.
    Question: How do you verify UI text without compromising the main functionality verification?
    Answer: Keep the functional assertion as the primary check and use soft assertions for UI copy or a separate test for copy checks.
    Follow-up questions and answers:
    - Q: What would you use for soft checks?
      A: expect.soft() so copy checks do not block the functional validation.
    - Q: How do you avoid brittle text checks?
      A: Use toContainText with stable substrings or regex for dynamic values.

13) Scenario: A page embeds a partner page inside an iframe.
    Question: How do you interact with an embedded page?
    Answer: Use frameLocator() for a stable iframe selector or page.frame() by name or URL.
    Example:
    ```
    const frame = page.frameLocator("iframe#partner");
    await frame.getByRole("button", { name: "Continue" }).click();
    ```
    Follow-up questions and answers:
    - Q: How do you wait for the iframe to load?
      A: Wait for a known element inside the frame or use frame.waitForSelector().
    - Q: What about cross-origin iframes?
      A: Interactions are still supported, but you cannot access frame DOM via evaluate.

14) Scenario: A kanban board supports drag and drop for cards.
    Question: How do you perform drag and drop in Playwright?
    Answer: Prefer locator.dragTo(), or use manual mouse actions when needed.
    Example:
    ```
    await page.locator("#card-a").dragTo(page.locator("#lane-done"));
    ```
    Follow-up questions and answers:
    - Q: When would you avoid dragTo?
      A: If the app requires a custom drag path or hover-based droppable behavior.
    - Q: How do you validate the drop?
      A: Assert the card appears in the target lane or an API call fired.

15) Scenario: A status label updates after a background job completes.
    Question: How do you use toPass and poll to stabilize checks?
    Answer: Use expect().toPass() for retrying an assertion block and expect.poll() for polling a value.
    Example:
    ```
    await expect(async () => {
      await page.reload();
      await expect(page.getByTestId("status")).toHaveText("Complete");
    }).toPass();

    await expect.poll(async () => {
      return (await page.getByTestId("status").textContent()) || "";
    }).toContain("Complete");
    ```
    Follow-up questions and answers:
    - Q: Which one is better for API polling?
      A: expect.poll() is ideal for polling values from fetch or API helpers.
    - Q: How do you avoid infinite retries?
      A: Set a timeout and ensure the condition is eventually true or fail fast.

16) Scenario: You need to validate 8 roles across the same login flow.
    Question: How do you utilize parameterized tests?
    Answer: Use a data table and generate tests dynamically.
    Example:
    ```
    const roles = ["admin", "editor", "viewer"];
    for (const role of roles) {
      test(`login as ${role}`, async ({ page }) => { /* ... */ });
    }
    ```
    Follow-up questions and answers:
    - Q: How do you keep test names readable in reports?
      A: Include key data in the test title or use test.step() for context.
    - Q: When should you avoid parameterization?
      A: When each scenario requires distinct setup and assertions.

17) Scenario: A profile page lets users upload and then remove a profile photo.
    Question: How do you upload a file and then remove it?
    Answer: Use setInputFiles() with a path or buffer, then clear with an empty array.
    Example:
    ```
    const input = page.locator("input[type=file]");
    await input.setInputFiles("fixtures/avatar.png");
    await input.setInputFiles([]);
    ```
    Follow-up questions and answers:
    - Q: How do you handle drag-and-drop uploads?
      A: Use page.setInputFiles() if the dropzone maps to a hidden input.
    - Q: How do you verify upload success?
      A: Check preview image, success toast, or API response.

18) Scenario: A report page triggers a file download after clicking a button.
    Question: How do you test a file download?
    Answer: Wait for the download event and then assert the file path or name.
    Example:
    ```
    const [download] = await Promise.all([
      page.waitForEvent("download"),
      page.getByRole("button", { name: "Download" }).click(),
    ]);
    const path = await download.path();
    ```
    Follow-up questions and answers:
    - Q: How do you validate file content?
      A: Use download.saveAs() and parse the file in Node.
    - Q: How do you handle multiple downloads?
      A: Wait for each download event triggered by a specific action.

19) Scenario: A confirm dialog appears when deleting a record.
    Question: How do you handle browser dialogs (alert, confirm, prompt)?
    Answer: Listen to the dialog event and accept or dismiss, optionally with text for prompts.
    Example:
    ```
    page.once("dialog", dialog => dialog.accept("Reason"));
    await page.getByRole("button", { name: "Delete" }).click();
    ```
    Follow-up questions and answers:
    - Q: Why use once instead of on?
      A: To avoid accidentally accepting dialogs from other steps.
    - Q: How do you assert dialog text?
      A: Inspect dialog.message() before accepting or dismissing.

20) Scenario: A button is visible but clicking it does nothing in CI.
    Question: How do you click, and what do you check if nothing happens?
    Answer: locator.click() uses the left button by default. Use { button: "right" } for right-click. If click does nothing, check for overlays, pointer-events: none, animation instability, hydration not finished, and event delegation readiness.
    Follow-up questions and answers:
    - Q: How do you mitigate overlays?
      A: Wait for the overlay to be hidden and assert the target is stable.
    - Q: When would you use force: true?
      A: Only when you have verified the UI is correct but the actionability check is too strict.

21) Scenario: A test needs to click the first row action in a dynamic table.
    Question: What is the difference between page.$() and locator()? Which should you use?
    Answer: page.$() returns an element handle snapshot and does not retry; locator() re-queries and auto-waits, so it is preferred.
    Follow-up questions and answers:
    - Q: What is a common failure with page.$()?
      A: The element becomes detached after a re-render.
    - Q: When do you need element handles?
      A: For lower-level APIs not exposed on locators, but it should be rare.

22) Scenario: A confirmation banner shows "Saved: Order 12345".
    Question: When would you use toHaveText vs toContainText?
    Answer: Use toHaveText for exact, stable text; use toContainText for partial or dynamic content.
    Follow-up questions and answers:
    - Q: Can toHaveText accept regex?
      A: Yes, it can accept regex and arrays for list items.
    - Q: How do you avoid flakiness with dynamic timestamps?
      A: Use toContainText for stable fragments or parse the value separately.

23) Scenario: A list renders multiple identical buttons.
    Question: What nth methods are available, and why should you avoid them?
    Answer: locator.first(), locator.last(), locator.nth(index). They are fragile because index ordering can change; prefer locating by role, text, or data attributes.
    Follow-up questions and answers:
    - Q: When is nth acceptable?
      A: When the order is guaranteed and not business-relevant.
    - Q: How do you reduce nth usage?
      A: Add stable test ids or use more precise filters.

24) Scenario: A button opens a new tab where you must validate a form.
    Question: How do you handle a new tab and interact with it?
    Answer: Wait for the popup or page event and then use the new page handle.
    Example:
    ```
    const [popup] = await Promise.all([
      page.waitForEvent("popup"),
      page.getByRole("button", { name: "Open" }).click(),
    ]);
    await popup.getByLabel("Email").fill("test@example.com");
    ```
    Follow-up questions and answers:
    - Q: What if the new page opens in a new context?
      A: Use browserContext.waitForEvent("page") and then wait for load.
    - Q: How do you close it safely?
      A: Use popup.close() after assertions to reduce resource usage.

25) Scenario: You want to attach debugging info when a test fails.
    Question: What is testInfo and how do you use it?
    Answer: testInfo contains metadata about the running test and can be used to attach artifacts or branch logic.
    Follow-up questions and answers:
    - Q: Give a practical example.
      A: Attach a screenshot or DOM snapshot in afterEach based on testInfo.status.
    - Q: What data is commonly used?
      A: testInfo.title, project, retry, and errors.

26) Scenario: A flow creates a record that later tests depend on.
    Question: What is serial mode in Playwright and when should you use it?
    Answer: Serial mode runs tests one by one in a describe block. It is useful when tests are interdependent, but better to avoid that by isolating data.
    Follow-up questions and answers:
    - Q: How do you enable it?
      A: test.describe.configure({ mode: "serial" }).
    - Q: What happens on failure?
      A: Remaining tests in the serial block are skipped and can be retried as a group.

27) Scenario: The team wants to reduce test time by running specs in parallel.
    Question: How do you perform parallel execution in Playwright?
    Answer: Use workers in config or set describe mode to parallel.
    Example:
    ```
    test.describe.configure({ mode: "parallel" });
    ```
    Follow-up questions and answers:
    - Q: What is the main risk of parallel tests?
      A: Shared state collisions and test data interference.
    - Q: How do you mitigate that?
      A: Create unique test data and isolate environments.

28) Scenario: You want to detect flaky tests.
    Question: What is the difference between retries and repeatEach?
    Answer: retries rerun a failed test until it passes or the limit is reached; repeatEach runs the test N times regardless of pass/fail to detect flakiness.
    Follow-up questions and answers:
    - Q: Does repeatEach create new contexts?
      A: Yes, each run is independent.
    - Q: When do you use retries?
      A: As a temporary mitigation while fixing flaky behavior.

29) Scenario: A third-party API is unstable and you need deterministic UI tests.
    Question: What is the difference between page.route(), route.fulfill(), and route.continue()?
    Answer: page.route() registers a handler; route.continue() lets the request reach the server; route.fulfill() returns a mocked response immediately.
    Follow-up questions and answers:
    - Q: How do you simulate a 500 error?
      A: route.fulfill({ status: 500, body: "Server error" }).
    - Q: How do you only mock one request and let others through?
      A: Use route.fulfill conditionally and route.continue() otherwise.

30) Scenario: You want to mock the users endpoint with controlled data.
    Question: How do you mock network requests in Playwright?
    Answer: Use page.route() and fulfill with a JSON payload.
    Example:
    ```
    await page.route("**/api/users", route =>
      route.fulfill({ json: { users: [{ id: 1, name: "Ana" }] } })
    );
    ```
    Follow-up questions and answers:
    - Q: How do you unroute after a test?
      A: Use page.unroute() in cleanup.
    - Q: How do you assert the request body?
      A: Read route.request().postDataJSON() inside the handler.

31) Scenario: A UI test fails and you need artifacts for debugging.
    Question: How do you take screenshots on failure?
    Answer: Configure screenshot: "only-on-failure" or capture in afterEach based on testInfo.status.
    Follow-up questions and answers:
    - Q: How do you capture full-page screenshots?
      A: page.screenshot({ fullPage: true }).
    - Q: How do you capture element-only screenshots?
      A: locator.screenshot() on the target element.

32) Scenario: A test is failing only in CI and you need to debug quickly.
    Question: How do you debug Playwright tests?
    Answer: Use PWDEBUG=1 or npx playwright test --debug, add page.pause(), and review traces in Trace Viewer.
    Follow-up questions and answers:
    - Q: How do you enable traces for failures?
      A: use: { trace: "retain-on-failure" } in config.
    - Q: What does Trace Viewer show?
      A: Steps, DOM snapshots, network, console logs, and screenshots over time.

33) Scenario: A flaky test needs a step-by-step timeline of what happened.
    Question: What is Trace Viewer in Playwright?
    Answer: Trace Viewer is an interactive UI that replays test actions with DOM snapshots, network activity, console logs, and screenshots to diagnose failures.
    Follow-up questions and answers:
    - Q: How do you open a trace?
      A: Use npx playwright show-trace trace.zip or open the HTML report that links to traces.
    - Q: When should you keep traces?
      A: Keep them on failure to control storage usage.

## Level 3 - Advanced (Scenario-based)

34) Scenario: Tests randomly fail only when running in parallel.
    Question: What are common root causes and fixes?
    Answer: Root causes include shared backend state, reused users, non-isolated data, rate limits, or websocket interference. Fix with unique test data, API-based setup, proper cleanup, and isolated tenants.
    Follow-up questions and answers:
    - Q: How do you generate unique data?
      A: Use UUIDs or per-worker prefixes in fixtures.
    - Q: How do you verify isolation is working?
      A: Run multiple workers and assert no cross-test data overlaps.

35) Scenario: The UI shows local times and date formatting varies by location.
    Question: How do you test time-zone sensitive features in CI?
    Answer: Set timezoneId per context, set TZ env in CI, and assert normalized formats. Prefer server-driven time in tests.
    Follow-up questions and answers:
    - Q: How do you set timezoneId?
      A: Use browser.newContext({ timezoneId: "America/Los_Angeles" }).
    - Q: How do you avoid system clock dependency?
      A: Use backend time or mock time sources in the app.

36) Scenario: A job scheduler uses "now" and timers, leading to flaky tests.
    Question: How do you test time-dependent features reliably?
    Answer: Use Playwright clock APIs when available (page.clock) or addInitScript to control Date and timers, then assert on fixed time.
    Follow-up questions and answers:
    - Q: What is the risk of real timers in CI?
      A: Slow or unstable environments cause timing drift.
    - Q: What is a safe alternative?
      A: Inject a deterministic clock and avoid reliance on setTimeout behavior.

37) Scenario: You need to test a browser extension that requires a real profile.
    Question: What is the difference between browser.newContext() and browserType.launchPersistentContext()?
    Answer: newContext() creates a clean, ephemeral context; launchPersistentContext() uses a real user profile on disk, useful for extensions and devtools.
    Follow-up questions and answers:
    - Q: What is the main tradeoff with persistent context?
      A: State can leak across tests if not cleaned.
    - Q: When would you prefer newContext?
      A: For most tests where isolation is required.

38) Scenario: A list re-renders frequently and Selenium reports stale elements.
    Question: How does Playwright avoid stale element references?
    Answer: Locators re-query the DOM on every action, actions retry until conditions are met, and elements are not cached.
    Follow-up questions and answers:
    - Q: Can you still get stale behavior?
      A: Yes, if you use element handles or page.$(), which snapshot elements.
    - Q: How do you avoid that?
      A: Use locators and avoid direct element handles.

39) Scenario: A flaky test passes on retry but you suspect hidden state pollution.
    Question: How do retries actually work in Playwright?
    Answer: Retries rerun the entire test from the beginning with a fresh context, so previous state is discarded.
    Follow-up questions and answers:
    - Q: Why is this important?
      A: It prevents retries from hiding stateful bugs.
    - Q: How do you log retry attempts?
      A: Use testInfo.retry to add logs or attachments.

40) Scenario: A site blocks automation-like behavior on public endpoints.
    Question: What are safe bot detection practices for test automation?
    Answer: Prefer a test environment or allowlist, disable bot detection in QA, avoid bypassing protections in production, and mimic real user flows with realistic timing.
    Follow-up questions and answers:
    - Q: Should you modify navigator.webdriver?
      A: Not for production targets; request a test-friendly environment instead.
    - Q: How do you document test environment needs?
      A: Capture them in a test strategy doc and CI setup.

41) Scenario: A click appears to work but no UI changes occur.
    Question: What do you check when a click succeeds but nothing happens?
    Answer: Check for overlays, z-index issues, pointer-events: none, unready event handlers, hydration not complete, or shadow DOM boundary issues. Assert the UI state change or network call you expect.
    Follow-up questions and answers:
    - Q: How do you validate the click actually fired?
      A: Assert a DOM change or intercept the expected network request.
    - Q: How do you detect instability?
      A: Use toHaveJSProperty on animations or wait for stable bounding box.
