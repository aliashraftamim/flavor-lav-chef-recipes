# Flavor Lav

A chef/recipe website built as a front-end practice project. Visitors can browse chefs on the home page, open a chef's details page, read a blog page (with a PDF download option), and view an about/story page. Sign-in, registration, and a user profile page are included, using Firebase Authentication, with the chef details route behind a private route.

## Tech

- React 18 with Vite
- React Router for routing
- Firebase Authentication
- Tailwind CSS with daisyUI, plus Material UI components
- `react-toastify`, `lottie-react`, lazy-loaded images

## Pages

- `/` — home (banner, chefs, story sections)
- `/details/:cId` — chef details (private route)
- `/blog` — blog
- `/about` — about / our story
- `/signin`, `/register`, `/profile` — auth and profile

## Run locally

```bash
npm install
npm run dev
```

Firebase configuration lives in `src/firebase/firebase.config.js`; use your own Firebase project config to run the auth features.

## Note

This is an early learning/practice project (a course assignment), kept as-is to show progress. It is not production software.
