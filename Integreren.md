Ik heb mijn website gedeployed met Vercel. Ik heb hiervoor de Svelte docs gebruikt.

Ik begon door dit te runnen in mijn terminal
```
npm i -D @sveltejs/adapter-vercel
```
Ik zette deze code daarna in mijn svelte.config.js

```
import adapter from '@sveltejs/adapter-vercel';

export default {
	kit: {
		adapter: adapter({
			// see the 'Deployment configuration' section below
		})
	}
};
```
In mijn +page.server.js heb ik mijn export const prerender = true; gewijzigd naar export const prerender = 'auto';

Hierna ging ik naar [Vercel](https://vercel.com/) en koos ik dit project om te deployen.