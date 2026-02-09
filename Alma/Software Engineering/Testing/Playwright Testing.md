# Playwright Testing 🎭

> E2E testing para aplicaciones web.

---

## Instalación

```bash
pip install playwright pytest-playwright
playwright install
```

---

## Test Básico

```python
# test_e2e.py
import pytest
from playwright.sync_api import Page


def test_homepage(page: Page):
    page.goto("http://localhost:3000")
    
    assert page.title() == "My App"
    
    page.click("text=Login")
    page.fill("input[name='email']", "user@test.com")
    page.fill("input[name='password']", "password123")
    page.click("button[type='submit']")
    
    assert page.url == "http://localhost:3000/dashboard"
```

---

## Async

```python
import pytest
from playwright.async_api import async_playwright


@pytest.mark.asyncio
async def test_async_flow():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page()
        
        await page.goto("http://localhost:3000")
        await page.click("text=Sign Up")
        
        await browser.close()
```

---

## Page Object Model

```python
class LoginPage:
    def __init__(self, page: Page):
        self.page = page
        self.email = page.locator("input[name='email']")
        self.password = page.locator("input[name='password']")
        self.submit = page.locator("button[type='submit']")
    
    async def login(self, email: str, password: str):
        await self.email.fill(email)
        await self.password.fill(password)
        await self.submit.click()


def test_login(page: Page):
    login_page = LoginPage(page)
    login_page.login("user@test.com", "pass")
```

---

## Conceptos Relacionados

- [[E2E Testing]] - End to end
- [[Selenium]] - Alternativa
- [[Integration Testing]] - Tests
- [[Software Engineering]] - Índice

---

*"Test what users actually do."*
