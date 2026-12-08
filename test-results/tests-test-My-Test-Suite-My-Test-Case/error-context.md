# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: tests\test.spec.js >> My Test Suite >> My Test Case
- Location: tests\test.spec.js:6:3

# Error details

```
Error: locator.textContent: Target page, context or browser has been closed
```

# Test source

```ts
  1  | const { chromium } = require('playwright');
  2  | const { test } = require('@playwright/test');
  3  | 
  4  | test.describe('My Test Suite', () => {
  5  |   //test('My Test Case', async () => {
  6  |   test('My Test Case', async ({ page }) => {
  7  |     // const browser = await chromium.launch();
  8  |     // const page = await browser.newPage();
  9  | 
  10 |     await authenticate(page);
  11 | 
  12 |     // await browser.close();
  13 |     });
  14 | });
  15 | 
  16 | async function authenticate(page) {
  17 |     await page.goto('https://bitheap.tech');
  18 |     await page.click('#menu-item-2330');
  19 |     
  20 |     // 아이디와 비밀번호 입력: 하드 코딩
  21 |     // await page.locator("[name='xoo-el-username']").fill("csh@duksung.ac.kr");
  22 |     // await page.locator("[name='xoo-el-password']").fill("SeTestPassword");
  23 |     
  24 |     // 아이디와 비밀번호 입력: 환경 변수 사용
  25 |     await page.locator("[name='xoo-el-username']").fill(process.env.BITHEAP_USERNAME);
  26 |     await page.locator("[name='xoo-el-password']").fill(process.env.PASS);
  27 | 
  28 |     // 'sign in' 버튼 클릭
  29 |     await page.getByRole('button', { name: 'Sign in', exact: true }).click();
  30 | 
> 31 |     const text = await page.locator('#menu-item-2333 > a').textContent();
     |                                                            ^ Error: locator.textContent: Target page, context or browser has been closed
  32 |     if(text !== 'Hello, 승훈') {
  33 |         console.error("The authentication failed.");
  34 |     } else {
  35 |         console.log("The authentication succeeded.");
  36 |     }
  37 |     await page.screenshot({ path: 'screenshot.png' });
  38 | }
  39 | 
```