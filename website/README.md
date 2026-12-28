# The website

A small Next.js site: home, about, privacy policy and terms. `/api-setup` fills it in with your details and puts it on your domain.

Run it yourself any time: `npm install`, then `npm run dev`, then open http://localhost:3000.

`lib/site.config.ts` holds the business name, phone, address and style. Every page reads from it.
