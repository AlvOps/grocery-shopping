# Contributing

Thanks for looking at the Grocery Shopping list. This is a small project, so the process is
light.

## Reporting a bug

Open an issue with:

- What you pasted or typed and what the list did with it
- Your browser and whether you were on phone or desktop
- Whether it still happens after a reload (the list is stored locally)

For parsing bugs, the exact pasted text is the report: include it.

## Sending a change

1. Fork the repo and create a branch.
2. Make your change in `index.html`. Keep it focused: one fix or feature
   per pull request.
3. Open the page, paste a messy multi-line list, tick items off, and reload
   to check the state survived. Say in the PR which browser you tested.

## Style

- One self-contained HTML file, offline-first, no build step and no new
  dependencies.
- Made for one hand and a shopping cart: big targets, phone-first.
- The list lives in the browser; nothing is sent anywhere.
