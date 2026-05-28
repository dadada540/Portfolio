<script>
    import Header from '$lib/header.svelte';
    import XIcon from '@iconify-svelte/simple-icons/x';
    import InstagramIcon from '@iconify-svelte/simple-icons/instagram';
    import GithubIcon from '@iconify-svelte/simple-icons/github';
    import SvelteIcon from '@iconify-svelte/simple-icons/svelte';
    import TypeScriptIcon from '@iconify-svelte/simple-icons/typescript';
    import TailwindIcon from '@iconify-svelte/simple-icons/tailwindcss';
    import AndroidIcon from '@iconify-svelte/simple-icons/android';
    import CsharpIcon from '@iconify-svelte/simple-icons/csharp';
    import PythonIcon from '@iconify-svelte/simple-icons/python';
    import JavascriptIcon from '@iconify-svelte/simple-icons/javascript';
    import CIcon from '@iconify-svelte/simple-icons/c';
    import FirebaseIcon from '@iconify-svelte/simple-icons/firebase';
    import UnityIcon from '@iconify-svelte/simple-icons/unity';
    import FlutterIcon from '@iconify-svelte/simple-icons/flutter';
    import FigmaIcon from '@iconify-svelte/simple-icons/figma';

</script>

<Header />

<main class="w-full h-full z-10 relative">

    <div class="flex justify-center items-center">

        <div class="box overflow-auto bg-white/20 backdrop-blur-md shadow-blue fixed top-0 bottom-0 left-0 right-0 m-20 rounded-4xl flex justify-center">

            <div class="flex flex-col items-center m-5">
                <img src="/images/icon.svg" alt="daikon-icon" class="w-40 h-40 m-10 drop-shadow-2xl border border-gray-400 drop-shadow-xl/80 bg-white rounded-full" />
                <h1 class="text-white text-4xl font-bold">daikon</h1>
                <div class="flex justify-center items-center mt-4 gap-5">
                    <a href="https://x.com/da1k0n_217" target="_blank" rel="noopener noreferrer">
                        <XIcon class="w-10 h-10 m-2 text-white" />
                    </a>
                    <a href="https://www.instagram.com/da1__k0n.217" target="_blank" rel="noopener noreferrer">
                        <InstagramIcon class="w-10 h-10 m-2 text-white" />
                    </a>
                    <a href="https://github.com/da1k0n217" target="_blank" rel="noopener noreferrer">
                        <GithubIcon class="w-10 h-10 m-2 text-white" />
                    </a>
                </div>
                <p class="text-white text-xl text-center mt-4">Webアプリ・ゲームを主に触ってます。<br>将来はシステムエンジニアになりたい！</p>

                <div class="mt-20">
                    <h1 class="text-white text-4xl font-bold">資格</h1>
                </div>
                <p class="text-white text-xl text-center mt-4">ITパスポート</p>
                <p class="text-white text-xl text-center mt-4">情報技術検定2級</p>
                <p class="text-white text-xl text-center mt-4">計算技術検定3級</p>
                <p class="text-white text-xl text-center mt-4">プログラミング検定/JS/レベル6</p>

                <div class="mt-20">
                    <h1 class="text-white text-4xl font-bold">スキル</h1>
                </div>
                <div class="grid grid-cols-4 items-center mt-4 gap-5">
                    <SvelteIcon class="w-10 h-10 m-2 text-white" />
                    <TypeScriptIcon class="w-10 h-10 m-2 text-white" />
                    <JavascriptIcon class="w-10 h-10 m-2 text-white" />
                    <TailwindIcon class="w-10 h-10 m-2 text-white" />
                    <CsharpIcon class="w-10 h-10 m-2 text-white" />
                    <PythonIcon class="w-10 h-10 m-2 text-white" />
                    <AndroidIcon class="w-10 h-10 m-2 text-white" />
                    <CIcon class="w-10 h-10 m-2 text-white" />
                    <FirebaseIcon class="w-10 h-10 m-2 text-white" />
                    <UnityIcon class="w-10 h-10 m-2 text-white" />
                    <FlutterIcon class="w-10 h-10 m-2 text-white" />
                    <FigmaIcon class="w-10 h-10 m-2 text-white" />
                    <p class="col-span-4 text-white text-sm text-center mt-2">and more...</p>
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