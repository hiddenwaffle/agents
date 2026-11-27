# Browser testing

- Check which browser tools the actual session provides before planning browser work. Browser features depend on the client and its configuration (for Codex, see its [browser documentation](https://learn.chatgpt.com/docs/browser)), and a model's ability alone does not provide a browser tool.
- Check the browser coverage a test actually exercises. [Playwright's WebKit](https://playwright.dev/docs/browsers#webkit) is not the Safari application, so do not report a WebKit run as a Safari test.
- The main instructions' Browsers and other processes rules still apply, regardless of the client loading them.
