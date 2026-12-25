# Group24 Reality website

The public property website for Group24 Reality: plots, villas and flats in Behror, Neemrana and Kotputli, with blogs, location pages, enquiry forms and the RWA registration form.

## Built with

Next.js, React and TypeScript, with Firebase for data.

## Run it on your computer

1. Run `npm install`.
2. Copy `.env.example` to `.env.local` and fill in your own Firebase values.
3. Run `npm run dev` and open http://localhost:3005.

## Where things are

- `src/app/`: the pages
- `src/app/api/public/`: receives the public forms
- `src/components/`: shared parts of the pages
- `scripts/`: one-time data jobs. Read one before you run it, because it can change real data.
- `docs/`: SEO and CRM notes

Never commit `.env` files or keys.
