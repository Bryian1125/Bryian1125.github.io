<script lang="ts">
import "../routes/layout.css";
import { onMount } from "svelte";
import GithubCalendar from "github-calendar";
import "github-calendar/dist/github-calendar-responsive.css";

onMount(() => GithubCalendar(".calendar", "bryian1125", { responsive: true }))
</script>

<style>
:global(.calendar .contrib-column) { display: none; }
:global(.sr-only) { display: none; }
:global(.calendar a[href^="#year-link"]) { display: none; }
:global(.calendar) { min-height: 0; padding-bottom: 0; margin-bottom: 0; }
:global(.contribution-graph-legend-level-1) { border-radius: 5px; }
</style>

<section class = "flex flex-row h-100 justify-center items-center gap-4 pb-10">
    <!-- github languages -->
    <div class = "h-full w-full borders p-2 mx-120">
        <p class ="text-2xl">>CONTRIBUTIONS_</p>
        <div class = "calendar">
        </div>
        <p class ="text-2xl">>TOP LANGUAGES_</p>
        <p>Top 5 Languages from my github by %</p>
        <div class = "">

        </div>
    </div>
</section>
