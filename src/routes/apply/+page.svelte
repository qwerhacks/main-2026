<svelte:head>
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

<section class="apply-section">
	<img class="apply-background" src="/apply/assets/apply_bg.png" alt="" />

	<nav class="apply-nav">
		<a href="/">Home</a>
		<a href="/faq">FAQ</a>
		<a href="/sponsors">Sponsors</a>
		<a href="/apply" aria-current="page">Apply</a>
	</nav>

	<h2 class="apply-title">
		Apply Now
	</h2>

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
	.apply-section {
		position: relative;
		width: 100%;
		min-height: 530px;
		margin: 0;
		padding: 95px 0 90px;
		box-sizing: border-box;
		display: flex;
		flex-direction: column;
		align-items: center;
		overflow: hidden;
		background: #064513;
		line-height: normal;
	}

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

	.apply-nav {
		position: absolute;
		top: 24px;
		right: 5%;
		display: flex;
		align-items: center;
		gap: 2vw;
		z-index: 20;
		line-height: normal;
	}

	.apply-nav a {
		font-family: 'Averia Serif Libre', serif;
		font-size: clamp(15px, 1.5vw, 28px);
		font-weight: 700;
		color: #ffffff;
		text-decoration: none;
		white-space: nowrap;
		transition: transform 0.2s ease;
	}

	.apply-nav a:hover {
		transform: scale(1.06);
	}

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

	@media (max-width: 900px) {
		.apply-title {
			font-size: 6vw;
		}

		.form-container {
			width: 70%;
		}
	}

	@media (max-width: 600px) {
		.apply-section {
			padding-top: 95px;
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
</style>
