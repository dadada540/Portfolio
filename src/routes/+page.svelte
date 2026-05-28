<script>

    import Header from '$lib/header.svelte';
    import XIcon from '@iconify-svelte/simple-icons/x';
    import InstagramIcon from '@iconify-svelte/simple-icons/instagram';

</script>

<Header />

<main class="w-full h-full z-10 relative">

    <div class="flex justify-center items-center">

        <div class="box overflow-auto bg-white/20 backdrop-blur-md shadow-blue fixed top-0 bottom-0 left-0 right-0 m-20 rounded-4xl flex justify-center">

            <div class="flex flex-col items-center">
                <img src="/images/icon.svg" alt="daikon-icon" class="w-40 h-40 m-10 drop-shadow-2xl border border-gray-400 drop-shadow-xl/80 bg-white rounded-full" />
                <h1 class="text-white text-4xl font-bold">daikon</h1>
                <div class="flex justify-center items-center mt-4 gap-5">
                    <a href="https://x.com/da1k0n_217" target="_blank" rel="noopener noreferrer">
                        <XIcon class="w-10 h-10 m-2 text-white" />
                    </a>
                    <a href="https://www.instagram.com/da1__k0n.217" target="_blank" rel="noopener noreferrer">
                        <InstagramIcon class="w-10 h-10 m-2 text-white" />
                    </a>
                </div>
                <p class="text-white text-xl text-center mt-4">Webアプリ・ゲームを主に触ってます。<br>将来はシステムエンジニアになりたい！</p>

                <div class="mt-20">
                    <h1 class="text-white text-4xl font-bold"></h1>
                </div>
            </div>  

        
        </div>

    </div>

</main>

<style>

    .box {
    scrollbar-width: none; /* Firefox */
    }

</style>