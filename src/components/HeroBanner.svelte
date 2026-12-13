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
<div class = "flex flex-col items-center justify-center w-full pt-30">
    <pre id = "animatedAscii" class = "text-[clamp(10px,4vw,24px)] leading-none animate">
{frameState ? frame1 : frame2}
    </pre>

    <pre class ="text-[clamp(5px,1.1vw,14px)] leading-[0.55]">
     ██╗       ██████╗ ██████╗ ██╗ █████╗ ███╗   ██╗     █████╗ ███████╗ █████╗ ██████╗ ██████╗  █████╗  ██████╗  █████╗ 

     ██║       ██╔══██╗██╔══██╗██║██╔══██╗████╗  ██║    ██╔══██╗╚══███╔╝██╔══██╗██╔══██╗██╔══██╗██╔══██╗██╔════╝ ██╔══██╗

     ██║       ██████╔╝██████╔╝██║███████║██╔██╗ ██║    ███████║  ███╔╝ ███████║██████╔╝██████╔╝███████║██║  ███╗███████║

██   ██║       ██╔══██╗██╔══██╗██║██╔══██║██║╚██╗██║    ██╔══██║ ███╔╝  ██╔══██║██╔══██╗██╔══██╗██╔══██║██║   ██║██╔══██║

╚█████╔╝██╗    ██████╔╝██║  ██║██║██║  ██║██║ ╚████║    ██║  ██║███████╗██║  ██║██║  ██║██║  ██║██║  ██║╚██████╔╝██║  ██║

 ╚════╝ ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝    ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═╝
    </pre>

    <p class = "text-[clamp(12px,1.25vw,23px)]  font-bold">
        Software Developer, Space Nerd
    </p>

    <p class ="text-[clamp(12px,1.25vw,20px)] font-bold text-justify max-w-3xl py-20 px-5">
        2nd year B.Sc Software Engineering student from Central Philippine University with a deep interest in space science. Currently diving into systems engineering, web development, & aerospace applications.
    </p>
</div>
