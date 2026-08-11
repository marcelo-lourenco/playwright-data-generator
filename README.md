# Automated Tests with Playwright and @box4dev/gerador-br

Generating Brazilian mock data with **Playwright** and the **@box4dev/gerador-br** library.

## Setup

**Prerequisites:**

* [Node.js](https://nodejs.org/) (includes npm)
* [Playwright](https://playwright.dev/): `npm i -D @playwright/test`

**Installation:**

1. Clone this repository.
2. Open your terminal in the project's root folder.
3. Install dependencies:

```bash
npm install
```

## Test Run

Examples of commands to run the tests:

```bash
npx playwright test --headed --project=chromium
npx playwright test --headed --project=webkit
npx playwright test --ui --project=chromium
npx playwright test
```

To view the HTML report of the results:

```bash
npx playwright show-report
```

## Main Dependencies

* [@playwright/test](https://www.npmjs.com/package/@playwright/test): Framework for UI test automation in browsers (Chromium, Firefox, WebKit).
* [@types/node](https://www.npmjs.com/package/@types/node): Contains type definitions for Node.js.
* [typescript](https://www.npmjs.com/package/typescript): TypeScript language for type-safe JavaScript development.
* [@box4dev/gerador-br](https://www.npmjs.com/package/@box4dev/gerador-br): Library to generate Brazilian mock data.

## Target Page

The auto-fill example will be on the following form:
[Formulário para Teste - Gerador BR](https://box4.dev/pt-br/brasil/formulario-teste/?utm_source=github&utm_medium=playwright_data_generator)

## Documentation

* [Playwright Documentation](https://playwright.dev/docs/intro)
* [@box4dev/gerador-br Documentation](https://box4.dev/pt-br/pacotes-npm/gerador-br/docs?utm_source=github&utm_medium=playwright_data_generator)
