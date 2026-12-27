# Todo App React

A to-do / pending-projects app built as an exercise for the Platzi intro-to-React course.

**Live demo:** https://luis122448.github.io/todo-app-react/

## Features

- Add projects through a modal form with a priority level (urgent, priority, background)
- Mark items as completed and delete them
- Search items by text, with a counter of completed items
- Data persisted in the browser with `localStorage` (no backend)
- Loading state while saved data is read

## Stack

- React 18 (Create React App / `react-scripts` 5)
- React Context and a custom `useLocalStorage` hook
- Bootstrap 5, react-datepicker, Font Awesome icons
- GitHub Pages (via the `gh-pages` package) for deployment

## Run locally

Requires Node.js 18 or later (tested with Node 22).

```bash
npm install
npm start        # dev server at http://localhost:3000
npm run build    # production build in ./build
npm run deploy   # build and publish ./build to the gh-pages branch
```

The live demo is served by GitHub Pages from the `gh-pages` branch.

## License

MIT, see [LICENSE](LICENSE).
