# Puppeteer vs Playwright

| What I want to do | Puppeteer | Playwright | What's different |
|---|---|---|---|
| Open a page | `await page.goto(url)` | `await page.goto(url)` | Same |
| Click a button | `await page.click('#buy')` | `await page.getByRole('button', { name: 'Buy' }).click()` | Finds by role and name, waits automatically |
| New Page | `await browser.newPage()` | none | each  test runs its own browser context |
| wait for x time | `await page.waitForTimeout(3000) | none | playwrite awaits until element is visible and actionable |