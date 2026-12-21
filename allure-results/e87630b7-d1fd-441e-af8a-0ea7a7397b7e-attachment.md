# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: 04_SessionStorage/14_TestOrange.spec.ts >> Login Tests >> Verify the list of side menu
- Location: tests/04_SessionStorage/14_TestOrange.spec.ts:18:9

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toBeVisible() failed

Locator: locator('//ul[@class=\'oxd-main-menu\']//span').first()
Expected: visible
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('//ul[@class=\'oxd-main-menu\']//span').first() with timeout 5000ms
  - waiting for locator('//ul[@class=\'oxd-main-menu\']//span').first()
  - Test timeout of 30000ms exceeded.

```

```yaml
- img "company-branding"
- heading "Login" [level=5]
- paragraph: "Username : Admin"
- paragraph: "Password : admin123"
- text:  Username
- textbox "Username"
- text:  Password
- textbox "Password"
- button "Login"
- paragraph: Forgot your password?
- link:
  - /url: https://www.linkedin.com/company/orangehrm/mycompany/
- link:
  - /url: https://www.facebook.com/OrangeHRM/
- link:
  - /url: https://twitter.com/orangehrm?lang=en
- link:
  - /url: https://www.youtube.com/c/OrangeHRMInc
- paragraph: OrangeHRM OS 5.9
- paragraph:
  - text: © 2005 - 2026
  - link "OrangeHRM, Inc":
    - /url: http://www.orangehrm.com
  - text: . All rights reserved.
- img "orangehrm-logo"
```

# Test source

```ts
  1  | import { test, expect } from '@playwright/test';
  2  | 
  3  | 
  4  | test.use({
  5  |     storageState: "./user-session.json"
  6  | });
  7  | 
  8  | test.describe("Login Tests", () => {
  9  | 
  10 |     test("Verify user is on the dashboard page", async ({ page }) => {
  11 | 
  12 |         await page.goto("https://opensource-demo.orangehrmlive.com/web/index.php/dashboard/index");
  13 |         let value = await page.locator("//h6[(text()='Dashboard')]").innerText();
  14 |         await expect(value).toBe("Dashboard");
  15 | 
  16 |     })
  17 | 
  18 |     test("Verify the list of side menu", async ({ page }) => {
  19 | 
  20 |         await page.goto("https://opensource-demo.orangehrmlive.com/web/index.php/dashboard/index");
  21 |         const elements = page.locator("//ul[@class='oxd-main-menu']//span");
> 22 |         await expect(elements.first()).toBeVisible();
     |                                        ^ Error: expect(locator).toBeVisible() failed
  23 |         let sideMenuCounts = await elements.count();
  24 | 
  25 |         let menu: string[] = [];
  26 |         for (let i = 0; i < sideMenuCounts; i++) {
  27 |             await menu.push(await elements.nth(i).innerText());
  28 |         }
  29 | 
  30 |         const expectedLabels: string[] = ["Admin", "PIM", "Leave", "Time", "Recruitment", "My Info", "Performance", "Dashboard", "Directory", "Maintenance", "Claim", "Buzz"];
  31 |         let expectedLabelsCounts = expectedLabels.length;
  32 |         let menuCounts = menu.length;
  33 | 
  34 |         if (expectedLabelsCounts === menuCounts) {
  35 | 
  36 |             for (let j = 0; j < sideMenuCounts; j++) {
  37 | 
  38 |                 await expect(expectedLabels[j] === menu[j]).toBe(true);
  39 | 
  40 |             }
  41 | 
  42 |         }
  43 | 
  44 |     })
  45 | })
  46 | 
```