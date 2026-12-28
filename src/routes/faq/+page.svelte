<script lang="ts">
	const faqs = [
        { q: 'When and where is QWER Hacks 2027?', a: 'January 16th to January 17th, 2027 (Sat - Sun) at ' +
        "UCLA's Palisades Room in Carnesale Commons." },
        { q: 'Who can attend QWER Hacks?', a: 'Anyone who is 18 or older, a member or ally of the LGBTQIA+ ' +
        'community, and enrolled in a post-secondary academic institution.' },
        { q: 'How about travel and transportation?', a: 'The hackathon venue does not allow sleeping overnight ' +
        'from 10pm-7am, so we highly recommend finding your own overnight accommodations. If that is not possible, ' +
        'please fill out this <a href="https://docs.google.com/forms/d/e/1FAIpQLSctD4Du4ZCsnZ8O5HQz3IRg0RvS6gn8njff5rXWwbQZc7jE5g/viewform" target="_blank" rel="noopener noreferrer">form</a>.' },
        { q: 'How do teams work?', a: 'Teams consist of 2-4 hackers! Each member should submit an application. ' +
            "Don't have a team? No worries! We'll help you find one at the hackathon!" },
        { q: 'What if I have no prior experience?', a: 'No worries! We will have mentors to help and beginner prizes.' },
        { q: 'How much does attending QWER Hacks cost?', a: "It's free!" }
    ];
</script>


<!-- FAQ SECTION -->
<section id="faq" class="faq-section">

    <!-- Wall Gradient -->
    <img
        class="wall"
        src="/faq/assets/Rectangle 2158.png"
        alt=""
    />

    <!-- String of stars across the top -->
    <img
        class="string-stars"
        src="/faq/assets/Group 348.png"
        alt=""
    />

    <!-- Navigation Bar -->
    <nav class="faq-nav">
        <a href="/">Home</a>
        <a href="/faq" aria-current="page">FAQ</a>
        <a href="/sponsors">Sponsors</a>
        <a href="/#apply">Apply</a>
    </nav>

    <!-- Parchment Title Banner -->
    <div class="title-banner">
        <img
            class="scroll"
            src="/faq/assets/scroll.png"
            alt=""
        />
        <h1 class="faq-title">FAQ</h1>
    </div>

    <!-- Questions -->
    <ul class="faq-list">
        {#each faqs as item}
            <li>
                <details name="faq">
                    <summary>{item.q}</summary>
                    <p>{@html item.a}</p>
                </details>
            </li>
        {/each}
    </ul>

    <!-- Decorative Room Scene -->
    <div class="scene" aria-hidden="true">

        <!-- Floor -->
        <img
            class="floor"
            src="/faq/assets/Rectangle 2157.png"
            alt=""
        />

        <!-- Window -->
        <img
            class="prop window"
            src="/faq/assets/Group 345.png"
            alt=""
        />

        <!-- Cat -->
        <img
            class="prop cat"
            src="/faq/assets/cat.png"
            alt=""
        />

        <!-- Table with books -->
        <img
            class="prop table"
            src="/faq/assets/Group 346.png"
            alt=""
        />

        <!-- Ink bottle -->
        <img
            class="prop ink"
            src="/faq/assets/ink.png"
            alt=""
        />

        <!-- Crystal ball -->
        <img
            class="prop orb"
            src="/faq/assets/magic-orb.png"
            alt=""
        />

        <!-- Table Candles -->
        <img
            class="prop candles-table"
            src="/faq/assets/Group 494.png"
            alt=""
        />

        <!-- Crow -->
        <img
            class="prop crow"
            src="/faq/assets/crow-png.png"
            alt=""
        />

        <!-- Floor Candles -->
        <img
            class="prop candles-floor"
            src="/faq/assets/Group 493.png"
            alt=""
        />

        <!-- Witch hat -->
        <img
            class="prop hat"
            src="/faq/assets/hat.png"
            alt=""
        />

        <!-- Pink sparkles -->
        <img
            class="prop pinkstars"
            src="/faq/assets/pinkstars.png"
            alt=""
        />
    </div>
</section>


<style>

	img {
		display: block;
		user-select: none;
		pointer-events: none;
	}

	.faq-section {
		position: relative;
		width: 100%;
		aspect-ratio: 5097 / 4503;
		overflow: hidden;
		background: #351e3e;
	}

	/* Wall gradient */
	.wall {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 82.7%;
	}

	/* String of stars */
	.string-stars {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: auto;
		z-index: 2;
	}

	/* Navigation bar */
	.faq-nav {
		position: absolute;
		top: 24px;
		right: 5%;
		display: flex;
		align-items: center;
		gap: 2vw;
		z-index: 20;
		line-height: normal;
	}

	.faq-nav a {
		font-family: 'Averia Serif Libre', serif;
		font-weight: 700;
		font-size: clamp(15px, 1.5vw, 28px);
		color: #ffffff;
		text-decoration: none;
		white-space: nowrap;
		text-shadow:
			-1px -1px 0 #2a1430,
			 1px -1px 0 #2a1430,
			-1px  1px 0 #2a1430,
			 1px  1px 0 #2a1430,
			 2px  3px 0 #2a1430;
		transition: transform 0.2s ease, color 0.2s ease;
	}

	.faq-nav a:hover,
	.faq-nav a:focus-visible {
		transform: scale(1.06);
	}

	/* Parchment title banner */
	.title-banner {
		position: absolute;
		top: 13.32%;
		left: 6.51%;
		width: 25.58%;
		z-index: 5;
	}

	.scroll {
		width: 100%;
		height: auto;
	}

	.faq-title {
		position: absolute;
		top: 52.5%;
		left: 52.4%;
		transform: translate(-50%, -50%);
		margin: 0;
		line-height: 1;
		white-space: nowrap;
		font-family: 'Enchanted Land', serif;
		font-size: 5.8vw;
		font-weight: 400;
		color: #3B1D10;
	}

	/* FAQ list */
	.faq-list {
		position: absolute;
		top: 29.3%;
		left: 13%;
		width: 38%;
		margin: 0;
		padding: 0;
		z-index: 10;
		list-style: none;

		font-family: 'Averia Serif Libre', serif;
		font-weight: 700;
		font-size: clamp(13px, 1.55vw, 40px);
		line-height: 1.42;
		color: #FFF8E0;

		text-shadow: 0 1px 4px rgba(30, 10, 40, 0.9);

		interpolate-size: allow-keywords;
	}

	.faq-list :global(a) {
		color: #FFB6D9;
		text-decoration: underline;
	}

	.faq-list :global(a:hover) {
		color: #FFFFFF;
	}

	details::details-content {
		block-size: 0;
		overflow: hidden;
		transition:
			block-size 0.5s ease,
			content-visibility 0.5s allow-discrete;
	}

	details[open]::details-content {
		block-size: auto;
	}

	summary {
		list-style: none;
		cursor: pointer;
		padding-left: 1.8em;
		text-indent: -1.8em;
		transition: color 0.3s ease;
	}

	summary::-webkit-details-marker { display: none; }

	summary::before {
		content: '✦';
		display: inline-block;
		width: 1.8em;
		text-indent: 0;
		text-align: center;
		transition: transform 0.3s ease;
	}

	summary:hover,
	details[open] summary {
		color: #FFB6D9;
	}

	details[open] summary::before {
		transform: scale(1.4);
	}

	details p {
		margin: 0.3em 0 0.6em 2.2em;
		font-size: 0.85em;
		line-height: 1.45;
	}

	.scene {
		position: absolute;
		inset: 0;
		pointer-events: none;
	}

	/* Floor */
	.floor {
		position: absolute;
		left: 0;
		bottom: 0;
		width: 100%;
		height: 18.97%; /* 854 / 4503 */
	}

	.prop {
		position: absolute;
		height: auto;
	}

	/* Window */
	.window {
		top: 23.36%;
		left: 52.5%;
		width: 39.18%;
		z-index: 1;
	}

	/* Cat */
	.cat {
		top: 32.78%;
		left: 76.67%;
		width: 16.09%;
		z-index: 2;
	}

	/* Table with books */
	.table {
		top: 48.15%;
		left: 0.55%;
		width: 44.46%;
		z-index: 3;
	}

	/* Ink bottle */
	.ink {
		top: 58.36%;
		left: 9.81%;
		width: 2.59%;
		z-index: 4;
	}

	/* Crystal ball */
	.orb {
		top: 50.28%;
		left: 11.54%;
		width: 9.2%;
		z-index: 4;
	}

	/* Table Candles */
	.candles-table {
		top: 49.74%;
		left: 22.21%;
		width: 10.24%;
		z-index: 4;
	}

	/* Crow */
	.crow {
		top: 45.66%;
		left: 32.49%;
		width: 15.38%;
		z-index: 5;
	}

	/* Floor Candles */
	.candles-floor {
		top: 74.88%;
		left: 46.22%;
		width: 7.46%;
		z-index: 4;
	}

	/* Witch hat */
	.hat {
		top: 70.71%;
		left: 56.5%;
		width: 17.36%;
		z-index: 4;
	}

	/* Pink sparkles */
	.pinkstars {
		top: 71.24%;
		left: 0;
		width: 96.31%;
		z-index: 6;
	}


	/* Mobile */
	@media (max-width: 600px) {

		/* Page flows normally; wall gradient stretched as background */
		.faq-section {
			aspect-ratio: auto;
			min-height: 100svh;
			display: flex;
			flex-direction: column;
			align-items: center;
			padding-top: 64px;
			box-sizing: border-box;
			background:
				url('/faq/assets/Rectangle 2158.png') top / 100% 100% no-repeat,
				#5c3a6b;
		}

		.wall {
			display: none;
		}

		.string-stars {
			width: 160%;
			max-width: none;
			left: -30%;
		}

		.title-banner {
			position: relative;
			top: auto;
			left: auto;
			width: min(78%, 360px);
			margin-top: 48px;
		}

		.faq-title {
			font-size: clamp(44px, 15vw, 72px);
		}

		.faq-list {
			position: relative;
			top: auto;
			left: auto;
			width: 100%;
			max-width: 560px;
			padding: 20px 24px 8px;
			box-sizing: border-box;
			font-size: 17px;
			line-height: 1.4;
		}

		.faq-list li + li {
			margin-top: 10px;
		}

		details p {
			font-size: 15px;
		}

		.scene {
			position: relative;
			inset: auto;
			width: 100%;
			aspect-ratio: 5097 / 3467;
			margin-top: auto;
		}

		.floor {
			height: 24.64%;
		}

		.window        { top: 0.47%; }
		.cat           { top: 12.7%; }
		.table         { top: 32.66%; }
		.ink           { top: 45.92%; }
		.orb           { top: 35.43%; }
		.candles-table { top: 34.73%; }
		.crow          { top: 29.43%; }
		.candles-floor { top: 67.38%; }
		.hat           { top: 61.96%; }
		.pinkstars     { top: 62.65%; }
	}

</style>
