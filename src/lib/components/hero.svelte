<script>
	import { onMount } from 'svelte';

	let daysLeft = 0;

	// updates the countdown based on the hackathon date
	function updateCountdown() {
		const eventDate = new Date('2027-01-16T00:00:00');
		const now = new Date();

		const difference = eventDate.getTime() - now.getTime();

		daysLeft = Math.max(
			0,
			Math.ceil(difference / (1000 * 60 * 60 * 24))
		);
	}

	// update countdown when page loads
	onMount(() => {
		updateCountdown();

		const timer = setInterval(updateCountdown, 60000);

		return () => clearInterval(timer);
	});
</script>


<svelte:head>
	<!-- fonts -->
	<link rel="preconnect" href="https://fonts.googleapis.com" />

	<link
		rel="preconnect"
		href="https://fonts.gstatic.com"
		crossorigin="anonymous"
	/>

	<link
		href="https://fonts.googleapis.com/css2?family=Aladin&family=Averia+Serif+Libre:wght@400;700&display=swap"
		rel="stylesheet"
	/>
</svelte:head>


<section class="hero">

	<!-- background -->
	<img
		class="landing-image"
		src="/landing/assets/landingaboutpage.png"
		alt="QWER Hacks landing page"
	/>


	<!-- header -->
	<!-- TODO: connect these to the correct sections/pages -->
	<nav class="hero-nav">
		<a href="/">Home</a>
		<a href="#faq">FAQ</a>
		<a href="#sponsors">Sponsors</a>
		<a href="#apply">Apply</a>
	</nav>


	<!-- title and date -->
	<div class="title-wrapper">

		<h1 class="title title-shadow">
			QWER Hacks
		</h1>

		<h1 class="title title-main">
			QWER Hacks
		</h1>

		<p class="date">
			Jan 16–17, 2027
		</p>

	</div>


	<!-- landing page stars -->
	<img
		class="castle-stars"
		src="/landing/assets/castletitlestars.png"
		alt=""
	/>

	<img
		class="title-stars"
		src="/landing/assets/titlestars.png"
		alt=""
	/>


	<!-- about page stars -->
	<img
		class="about-stars"
		src="/landing/assets/aboutstar1.png"
		alt=""
	/>

	<img
		class="about-stars-two"
		src="/landing/assets/aboutstar2.png"
		alt=""
	/>


	<!-- countdown -->
	<div class="countdown">

		<div class="count-number">
			{daysLeft}
		</div>

		<div class="count-label">
			DAYS LEFT
		</div>

	</div>

</section>

<!-- APPLY SECTION -->
<section id="apply" class="apply-section">

    <!-- Apply background image -->
    <img
        class="apply-background"
        src="/apply/assets/apply_bg.png"
        alt=""
    />

    <!-- Apply heading -->
    <h2 class="apply-title">
        Apply Now
    </h2>

    <!-- Google Form -->
    <div class="form-container">

        <iframe
            src="https://docs.google.com/forms/d/e/1FAIpQLSf28hGnPQXXdS9SxAcyuvui0jJc4sKNYvJnNaLvi1ubBe1yrA/viewform?embedded=true"
            title="QWER Hacks Application Form"
            width="100%"
            height="700"
            frameborder="0"
        >
            Loading…
        </iframe>

    </div>

</section>

<style>

	/* basic page setup */
	:global(html),
	:global(body) {
		margin: 0;
		padding: 0;

		width: 100%;
		min-height: 100%;

		background: #246833;
	}

	:global(body) {
		overflow-x: hidden;
	}


	/* main hero section */
	.hero {
		position: relative;

		width: 100%;

		margin: 0;
		padding: 0;

		line-height: 0;

		background: #246833;

		overflow: hidden;
	}


	/* background image */
	.landing-image {
		display: block;

		width: 100%;
		height: auto;

		margin: 0;
		padding: 0;
	}


	/* header */
	.hero-nav {
		position: absolute;

		top: 1.7%;
		right: 10%;

		display: flex;
		align-items: center;

		gap: 2vw;

		z-index: 20;

		line-height: normal;
	}

	.hero-nav a {
		font-family: 'Averia Serif Libre', serif;

		font-size: clamp(18px, 1.7vw, 34px);

		font-weight: 700;

		color: #ffffff;

		text-decoration: none;

		white-space: nowrap;

		transition: transform 0.2s ease;
	}

	.hero-nav a:hover {
		transform: scale(1.06);
	}


	/* title and date positioning */
	.title-wrapper {
		position: absolute;

		top: 6.7%;
		left: 6.2%;

		width: 58%;

		line-height: normal;

		z-index: 10;
	}


	/* main title */
	.title {
		margin: 0;

		font-family: 'Aladin', serif;

		font-size: clamp(84px, 10vw, 195px);

		font-weight: 400;

		white-space: nowrap;

		line-height: 0.88;

		letter-spacing: 0;

		-webkit-text-stroke: 0;

		text-shadow: none;
	}


	/* blue shadow behind title */
	.title-shadow {
		position: absolute;

		top: 7px;
		left: 9px;

		color: #197db9;

		-webkit-text-stroke: 0;

		text-shadow: none;

		z-index: 0;
	}


	/* white title on top */
	.title-main {
		position: relative;

		color: #ffffff;

		-webkit-text-stroke: 0;

		text-shadow: none;

		z-index: 1;
	}


	/* event date */
	.date {
		position: relative;

		margin: 4% 0 0 0;

		width: 100%;

		text-align: center;

		font-family: 'Averia Serif Libre', serif;

		font-size: clamp(34px, 3.6vw, 72px);

		font-weight: 700;

		color: #ffffff;

		line-height: 1;

		white-space: nowrap;

		z-index: 2;
	}


	/* stars around castle/title */
	.castle-stars {
		position: absolute;

		top: 13.2%;
		left: 7.2%;

		width: 68%;
		height: auto;

		z-index: 8;

		pointer-events: none;
		user-select: none;

		transform-origin: center center;

		animation:
			castleStarPulse 2.4s ease-in-out infinite;
	}


	/* stars near main title */
	.title-stars {
		position: absolute;

		top: 3.8%;
		left: 3.8%;

		width: 55%;
		height: auto;

		z-index: 9;

		pointer-events: none;
		user-select: none;

		transform-origin: center center;

		animation:
			titleStarPulse 2.8s ease-in-out infinite;

		animation-delay: -0.8s;
	}


	/* first set of stars in about section */
	.about-stars {
		position: absolute;

		top: 58.5%;
		left: 14.5%;

		width: 67%;
		height: auto;

		z-index: 9;

		pointer-events: none;
		user-select: none;

		transform-origin: center center;

		animation:
			aboutStarPulse 2.6s ease-in-out infinite;

		animation-delay: -1.1s;
	}


	/* second set of stars in about section */
	.about-stars-two {
		position: absolute;

		top: 57%;
		left: 18%;

		width: 63%;
		height: auto;

		z-index: 9;

		pointer-events: none;
		user-select: none;

		transform-origin: center center;

		animation:
			aboutStarTwoPulse 2.8s ease-in-out infinite;

		animation-delay: -0.6s;
	}


	/* subtle star twinkling */
	@keyframes castleStarPulse {

		0% {
			transform: scale(1);
		}

		50% {
			transform: scale(1.018);
		}

		100% {
			transform: scale(1);
		}
	}


	@keyframes titleStarPulse {

		0% {
			transform: scale(1);
		}

		50% {
			transform: scale(1.018);
		}

		100% {
			transform: scale(1);
		}
	}


	@keyframes aboutStarPulse {

		0% {
			transform: scale(1);
		}

		50% {
			transform: scale(1.025);
		}

		100% {
			transform: scale(1);
		}
	}


	@keyframes aboutStarTwoPulse {

		0% {
			transform: scale(1);
		}

		50% {
			transform: scale(1.025);
		}

		100% {
			transform: scale(1);
		}
	}


	/* countdown inside wreath */
	.countdown {
		position: absolute;

		top: 11.8%;
		right: 8.25%;

		width: 11%;

		display: flex;

		flex-direction: column;

		align-items: center;

		justify-content: center;

		color: #ffffff;

		line-height: normal;

		z-index: 10;

		transform: rotate(4deg);
	}


	.count-number {
		font-family: 'Aladin', serif;

		font-size: clamp(55px, 5.8vw, 115px);

		font-weight: 400;

		line-height: 0.8;

		color: #ffffff;
	}


	.count-label {
		margin-top: 12%;

		font-family: 'Averia Serif Libre', serif;

		font-size: clamp(10px, 0.9vw, 18px);

		font-weight: 700;

		letter-spacing: 0.04em;

		white-space: nowrap;

		color: #ffffff;
	}


	/* tablet adjustments */
	@media (max-width: 900px) {

		.hero-nav {
			top: 1.7%;
			right: 10%;

			gap: 2vw;
		}

		.hero-nav a {
			font-size: 1.7vw;
		}


		.title-wrapper {
			top: 6.7%;
			left: 6.2%;

			width: 60%;
		}


		.title {
			font-size: 10vw;
		}


		.title-shadow {
			top: 4px;
			left: 5px;
		}


		.date {
			margin-top: 4%;
			margin-left: 0;

			width: 100%;

			text-align: center;

			font-size: 3.6vw;
		}


		.castle-stars {
			top: 13.2%;
			left: 7.2%;

			width: 68%;
		}


		.title-stars {
			top: 3.8%;
			left: 3.8%;

			width: 55%;
		}


		.about-stars {
			top: 58.5%;
			left: 14.5%;

			width: 67%;
		}


		.about-stars-two {
			top: 57%;
			left: 18%;

			width: 63%;
		}


		.countdown {
			top: 11.8%;
			right: 8.25%;

			width: 11%;
		}


		.count-number {
			font-size: 5.8vw;
		}


		.count-label {
			margin-top: 12%;

			font-size: 0.9vw;
		}
	}


	/* mobile adjustments */
	@media (max-width: 600px) {

		.hero-nav {
			top: 1.7%;
			right: 10%;

			gap: 2vw;
		}

		.hero-nav a {
			font-size: 2.2vw;
		}


		.title-wrapper {
			top: 6.5%;
			left: 6.2%;

			width: 62%;
		}


		.title {
			font-size: 10vw;
		}


		.title-shadow {
			top: 2px;
			left: 3px;
		}


		.date {
			margin-top: 4%;
			margin-left: 0;

			width: 100%;

			text-align: center;

			font-size: 3.7vw;
		}


		.castle-stars {
			top: 13.2%;
			left: 7.2%;

			width: 68%;
		}


		.title-stars {
			top: 3.8%;
			left: 3.8%;

			width: 55%;
		}


		.about-stars {
			top: 58.5%;
			left: 14.5%;

			width: 67%;
		}


		.about-stars-two {
			top: 57%;
			left: 18%;

			width: 63%;
		}


		.countdown {
			top: 11.8%;
			right: 8.25%;

			width: 11%;
		}


		.count-number {
			font-size: 5.8vw;
		}


		.count-label {
			margin-top: 12%;

			font-size: 0.9vw;
		}
	}


	/* don't animate stars if reduced motion is turned on */
	@media (prefers-reduced-motion: reduce) {

		.title-stars,
		.castle-stars,
		.about-stars,
		.about-stars-two {
			animation: none;
		}
	}

	/* apply section */

	.apply-section {
		position: relative;

		width: 100%;

		min-height: 530px;

		margin: 0;
		padding: 15px 0 90px;

		box-sizing: border-box;

		display: flex;
		flex-direction: column;
		align-items: center;

		overflow: hidden;

		background: #064513;

		line-height: normal;
	}


	/* Apply background image */

	.apply-background {
		position: absolute;

		top: 0;
		left: 0;

		width: 100%;
		height: 100%;

		object-fit: cover;
		object-position: top center;

		z-index: 0;

		pointer-events: none;
	}


	/* Apply heading */

	.apply-title {
		position: relative;

		margin: 0 0 35px;

		font-family: 'Aladin', serif;

		font-size: clamp(40px, 5vw, 85px);

		font-weight: 400;

		color: #fff0c9;

		text-align: center;

		z-index: 2;
	}


	/* Google Form */

	.form-container {
		position: relative;
		width: 62%;
		max-width: 700px;
		background: transparent;
		z-index: 2;
		border-radius: 12px;
		overflow: hidden;
	}

	.form-container iframe {
		display: block;

		width: 100%;
		height: 700px;

		border: none;
	}


	/* Tablet */

	@media (max-width: 900px) {

		.apply-title {
			font-size: 6vw;
		}

		.form-container {
			width: 70%;
		}

	}


	/* Mobile */

	@media (max-width: 600px) {

		.apply-section {
			padding-top: 15px;
			padding-bottom: 60px;
		}

		.apply-title {
			font-size: 9vw;
			margin-bottom: 25px;
		}

		.form-container {
			width: 82%;
		}

		.form-container iframe {
			height: 700px;
		}

	}


	/* Decorative stars */

	.apply-stars {
		position: absolute;

		top: 25px;
		left: 12%;

		width: 65px;
		height: auto;

		pointer-events: none;

		z-index: 2;

		animation: aboutStarPulse 2.6s ease-in-out infinite;
	}


	.apply-stars-two {
		position: absolute;

		top: 45px;
		right: 30%;

		width: 55px;
		height: auto;

		pointer-events: none;

		z-index: 2;

		animation: aboutStarTwoPulse 2.8s ease-in-out infinite;
	}


	/* Tablet */

	@media (max-width: 900px) {

		.apply-section {
			padding-top: 15px;
		}

		.apply-title {
			font-size: 6vw;
		}

		.form-container {
			width: 70%;
		}

	}


	/* Mobile */

	@media (max-width: 600px) {

		.apply-section {
			padding-top: 15px;
			padding-bottom: 60px;
		}

		.apply-title {
			font-size: 9vw;
			margin-bottom: 25px;
		}

		.form-container {
			width: 82%;
		}

		.form-container iframe {
			height: 700px;
		}

		.apply-stars {
			width: 40px;
			left: 5%;
		}

		.apply-stars-two {
			width: 35px;
			right: 12%;
		}

	}

</style>