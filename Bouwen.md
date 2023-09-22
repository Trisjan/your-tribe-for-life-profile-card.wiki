# Installatie
Om prismic met sveltekit te kunnen laten draaien moest ik de volgende stappen ondergaan.

## Prismic
### Repo aanmaken
Op prismic moest ik een repository aanmaken.

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/0330e1f8-8aeb-4cba-a465-96f86f38e121" width="900px">

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/0423fc5d-117f-4b7b-bf67-82f08fcba6a5" width="900px">

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/d757580b-dbb1-4a3e-9d75-086ef38add4a" width="900px">

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/d7b167cc-a453-4047-9630-a23d2ad7fe69" width="900px">

### Repo lokaal draaien
De repo moet je lokaal laten draaien dus daarvoor liet primic mij het volgende doen.

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/3723c40e-b71f-4d46-8cae-2d94f24065fd" width="200px">
<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/2352f3fe-463b-43ea-9bba-52422b894f54" width="200px">

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/a8739543-4dbf-4ee1-8941-af23ee3f5816" width="200px">
<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/8a6eefc3-8836-4994-811b-afbdd9b7a0ca" width="200px">

Wat ik dus deed was het volgende:
Ik runde deze commands in mijn terminal lokaal in vs code in de repo.
```
npx @slicemachine/init@latest --repository visitekaartjee --starter sveltekit-starter-prismic-minimal
```

```
cd profile-card
```

```
npm install
```


```
npm run dev
```

### Repository inrichten
Ik heb eerst een slice aangemaakt waarin ik content kan toevoegen.

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/4e01cd7e-2859-4ec0-b743-110929d869cc" width="900px">

Daarna heb ik in de slice fields aangemaakt zodat ik in prismic daarna data kan toevoegen

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/b148d0cc-c9f7-4056-b071-0f2a1227033a" width="900px">

Vervolgens ben ik naar de site van prismic gegaan en heb ik daar ingelogd en heb ik in de repository data toegevoegd.

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/f2495979-411b-462d-809c-786915ce860f" width="900px">

## Sveltekit
Om met de data te kunnen werken uit prismic heb ik het volgende toegepast:

### Slicemachine
In de slicemachine heb ik fields aangemaakt en daar heb ik code snippets kunnen krijgen die ik alleen hoefde te implementeren in mijn code

<img src="https://github.com/Trisjan/your-tribe-for-life-profile-card/assets/74552944/ff39a68b-eb6e-4ecb-a86d-cea6a61fdd9a" width="900px">

Daarna heb ik dit in mijn code gezet

``` html
<section class="profile-card">
	<section class="leftside">
		<h1 class="leftside-top">
			<PrismicRichText field={slice.primary.name} />
		</h1>
		<section class="leftside-middle">
			<PrismicImage field={slice.primary.logo} class="logo" />
		</section>
		<section class="leftside-bottom">
			<PrismicRichText field={slice.primary.info_student} />
			<PrismicRichText field={slice.primary.info_opleiding} />
			<PrismicRichText field={slice.primary.email} />
			<section class="leftside-bottom-socials">
				<PrismicLink field={slice.primary.github}><PrismicImage field={slice.primary.logo_github} /></PrismicLink>
				<PrismicLink field={slice.primary.linkedin}><PrismicImage field={slice.primary.logo_linkedin} /></PrismicLink>
				<PrismicLink field={slice.primary.instagram}><PrismicImage field={slice.primary.logo_insta} /></PrismicLink>
			</section>
		</section>
	</section>
	<section class="rightside">
		<PrismicImage field={slice.primary.profile_picture} class="profilepicture"/>
	</section>
</section>
```