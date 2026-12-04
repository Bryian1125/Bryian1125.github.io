<!-- scripts -->
<script lang="ts">
import { onMount } from 'svelte';
import '../routes/layout.css'
const frame1=
`    ██          ██
      ██      ██
    ██████████████
  ████  ██████  ████
██████████████████████
██  ██████████████  ██
██  ██          ██  ██
      ████  ████`;

const frame2=
`    ██          ██
██    ██      ██    ██
██  ██████████████  ██
██████  ██████  ██████
██████████████████████
  ██████████████████
    ██          ██
  ██              ██`;

let frameState = $state(true);

onMount(() => {
    const timer = setInterval(() => {
        frameState = !frameState;
    }, 500);

    return () => clearInterval(timer);
});
</script>

<!-- style -->
<style>
    .animate {
        animation: moveUpDown 2.5s ease-in-out infinite;
    }

    @keyframes moveUpDown {
        0%, 100% {
            transform: translateY(0);
        }
        50% {
            transform: translateY(-20px);
        }
    }
</style>

<!-- Component stuff -->
<div class = "flex flex-col items-center justify-center w-full min-h-64 pt-30">
    <pre id = "animatedAscii" class = "text-2xl leading-none animate">
{frameState ? frame1 : frame2}
    </pre>

    <pre class ="text-sm leading-[0.55]">
     ██╗       ██████╗ ██████╗ ██╗ █████╗ ███╗   ██╗     █████╗ ███████╗ █████╗ ██████╗ ██████╗  █████╗  ██████╗  █████╗ 

     ██║       ██╔══██╗██╔══██╗██║██╔══██╗████╗  ██║    ██╔══██╗╚══███╔╝██╔══██╗██╔══██╗██╔══██╗██╔══██╗██╔════╝ ██╔══██╗

     ██║       ██████╔╝██████╔╝██║███████║██╔██╗ ██║    ███████║  ███╔╝ ███████║██████╔╝██████╔╝███████║██║  ███╗███████║

██   ██║       ██╔══██╗██╔══██╗██║██╔══██║██║╚██╗██║    ██╔══██║ ███╔╝  ██╔══██║██╔══██╗██╔══██╗██╔══██║██║   ██║██╔══██║

╚█████╔╝██╗    ██████╔╝██║  ██║██║██║  ██║██║ ╚████║    ██║  ██║███████╗██║  ██║██║  ██║██║  ██║██║  ██║╚██████╔╝██║  ██║

 ╚════╝ ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝    ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═╝
    </pre>

    <p class = "text-xl font-bold">
        Software Developer, Space Nerd
    </p>

    <p class ="text-lg font-bold text-justify w-3xl py-20">
        2nd year B.Sc Software Engineering student from Central Philippine University with a deep interest in space science. Currently diving into systems engineering, web development, & aerospace applications.
    </p>
</div>
