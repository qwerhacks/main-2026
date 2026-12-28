
<div class="sponsors-page">

    <!-- Navigation bar -->
    <nav class="sponsors-nav">
        <a href="/">Home</a>
        <a href="/#faq">FAQ</a>
        <a href="/sponsors">Sponsors</a>
        <a href="/#apply">Apply</a>
    </nav>

    <!-- Stationary background -->
    <div class="background-layer">
        <img
            class="cloud cloud-top-left"
            src="/sponsors/assets/cloud-top-left.svg"
            alt=""
        />

        <img
            class="cloud cloud-top-right"
            src="/sponsors/assets/cloud-top-right.svg"
            alt=""
        />

        <img
            class="cloud cloud-middle-left"
            src="/sponsors/assets/cloud-middle-left.svg"
            alt=""
        />

        <img
            class="cloud cloud-bottom-right"
            src="/sponsors/assets/cloud-bottom-right.svg"
            alt=""
        />
    </div>

    <!-- Scrolling foreground -->
    <main class="content-layer">

        <div class="sponsors-section">

            <!-- Parchment title banner -->
            <div class="title-banner">
                <img
                    class="scroll"
                    src="/sponsors/assets/scroll.svg"
                    alt=""
                />
                <h1>Sponsors</h1>
            </div>

            <!-- Sponsor logos -->
            <div class="sponsor-logos">

                <!-- Row 1: TGIF and Boeing -->
                <div class="sponsor-row">
                    <img
                        src="/sponsors/assets/tgif.png"
                        alt="The Green Initiative Fund"
                    />
                    <img
                        src="/sponsors/assets/boeing.png"
                        alt="Boeing"
                    />
                </div>

                <!-- Row 2: Moog and PPG -->
                <div class="sponsor-row">
                    <img
                        src="/sponsors/assets/moog.png"
                        alt="Moog"
                    />
                    <img
                        src="/sponsors/assets/ppg.png"
                        alt="PPG"
                    />
                </div>

                <!-- Row 3: SWE and Adobe -->
                <div class="sponsor-row">
                    <img
                        src="/sponsors/assets/swe.png"
                        alt="Society of Women Engineers"
                    />
                    <img
                        src="/sponsors/assets/adobe.png"
                        alt="Adobe"
                    />
                </div>

                <!-- Row 4: USAC -->
                <div class="sponsor-row">
                    <img
                        src="/sponsors/assets/usac.png"
                        alt="Undergraduate Students Association Council"
                    />
                </div>

            </div>

            <!-- Decorative unicorns -->
            <img
                class="unicorn unicorn-platform"
                src="/sponsors/assets/unicorn-platform.png"
                alt=""
            />

            <img
                class="unicorn unicorn-small"
                src="/sponsors/assets/unicorn2.png"
                alt=""
            />

            <!-- Decorative sparkles -->
            <img
                class="stars stars-top-left"
                src="/sponsors/assets/stars-top-left.svg"
                alt=""
            />

            <img
                class="stars stars-top-right"
                src="/sponsors/assets/stars-top-right.svg"
                alt=""
            />

            <img
                class="stars stars-bottom-left"
                src="/sponsors/assets/stars-bottom-left.svg"
                alt=""
            />

            <img
                class="stars stars-bottom-right"
                src="/sponsors/assets/stars-bottom-right.svg"
                alt=""
            />

        </div>

    </main>

</div>

<style>
    .sponsors-page {
        min-height: 100vh;
        position: relative;
        isolation: isolate;
    }

    /* Stationary background */
    .background-layer {
        position: fixed;
        inset: 0;
        background: linear-gradient(
            to bottom,
            #3D2967,
            #A776C0
        );
        z-index: -1;
        overflow: hidden;
        pointer-events: none;
    }

    /* Shared cloud properties */
    .cloud {
        position: absolute;
        height: auto;
    }

    /* Individual cloud positioning */
    .cloud-top-left {
        top: 6%;
        left: -3%;
        width: 25%;
    }

    .cloud-top-right {
        top: 24%;
        right: -3%;
        width: 27%;
    }

    .cloud-middle-left {
        top: 45%;
        left: -3%;
        width: 19%;
    }

    .cloud-bottom-right {
        bottom: 10%;
        right: -3%;
        width: 36%;
    }

    /* Scrolling foreground */
    .content-layer {
        position: relative;
        min-height: 100vh;
        padding-top: 120px;
        overflow-x: clip;
    }

    /* Shared foreground container */
    .sponsors-section {
        position: relative;
        width: 100%;
    }

    /* Parchment title banner */
    .title-banner {
        position: relative;
        width: 30%;
        min-width: 240px;
        max-width: 480px;
        margin: 0 auto;
    }

    .scroll {
        width: 100%;
        height: auto;
        display: block;
    }

    .title-banner h1 {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        font-family: 'Enchanted Land', serif;
        font-size: clamp(36px, 4.5vw, 72px);
        font-weight: normal;
        color: #3B2012;
        line-height: 1;
    }

    /* Sponsor logo layout */
    .sponsor-logos {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 12px;
        margin: 40px auto 0;
        width: 90%;
        padding-bottom: 100px;
    }

    /* Individual sponsor rows */
    .sponsor-row {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 16px;
        max-width: 100%;
    }

    /* Individual sponsor images */
    .sponsor-row img {
        height: clamp(50px, 8vw, 140px);
        width: auto;
        min-width: 0;
        object-fit: contain;
    }

    /* Shared unicorn properties */
    .unicorn {
        position: absolute;
        height: auto;
        pointer-events: none;
    }

    /* Large unicorn with cloud platform */
    .unicorn-platform {
        width: 22%;
        max-width: 350px;
        left: 8%;
        bottom: 5%;
    }

    /* Small unicorn */
    .unicorn-small {
        width: 12%;
        max-width: 190px;
        right: 17%;
        top: 0;
    }

    /* Shared sparkle properties */
    .stars {
        position: absolute;
        height: auto;
        pointer-events: none;
    }

    /* Sparkles to the left of the parchment */
    .stars-top-left {
        width: 8%;
        left: 23%;
        top: 12%;
    }

    /* Sparkles around the small unicorn */
    .stars-top-right {
        width: 25%;
        right: 10.33%;
        top: 3%;
    }

    /* Sparkles around the large unicorn */
    .stars-bottom-left {
        width: 24%;
        left: 9%;
        bottom: 14%;
    }

    /* Sparkles beside Adobe */
    .stars-bottom-right {
        width: 8%;
        right: 21%;
        top: 57%;
    }

    /* Narrower, taller windows */
    @media (max-aspect-ratio: 1/1) {
        .content-layer {
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: center;
            padding-top: 80px;
            padding-bottom: 40px;
        }
    }

    /* Mobile-specific adjustments */
    @media (max-width: 600px) {

        /* Small unicorn */
        .unicorn-small {
            width: 14%;
            right: 4%;
            top: -8%;
        }

        /* Top-left sparkles */
        .stars-top-left {
            width: 10%;
            left: 5%;
            top: 17%;
        }

        /* Sparkles around the small unicorn */
        .stars-top-right {
            width: 25%;
            right: 1%;
            top: -7%;
        }

        /* Bottom-right sparkles */
        .stars-bottom-right {
            width: 10%;
            right: 2%;
            top: 65%;
        }
    }

    /* Navigation bar */
    .sponsors-nav {
        position: absolute;
        top: 24px;
        right: 5%;
        display: flex;
        align-items: center;
        gap: 2vw;
        z-index: 20;
        line-height: normal;
    }

    .sponsors-nav a {
        font-family: 'Averia Serif Libre', serif;
        font-size: clamp(15px, 1.5vw, 28px);
        font-weight: 700;
        color: #ffffff;
        text-decoration: none;
        white-space: nowrap;
        transition: transform 0.2s ease;
    }

    .sponsors-nav a:hover {
        transform: scale(1.06);
    }

</style>
