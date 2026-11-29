<script lang="ts">
import "../routes/layout.css";
import { onMount } from "svelte";
import GithubCalendar from "github-calendar";
import "github-calendar/dist/github-calendar-responsive.css";

onMount(() => GithubCalendar(".calendar", "bryian1125", { responsive: true }))
</script>

<style>

    .calendar :global(table) { width: 100%; height: 100px; border-collapse: separate;  border-spacing: 1px; }
    .calendar :global(td) { height: auto; }
    .calendar :global(.contrib-column) { display: none; }
    .calendar :global(.sr-only) { display: none; }

    .calendar :global(a[href^="#year-link"]) { display: none; }

    .calendar :global([data-level="0"]) { background-color: #bfbfbf !important; }
    .calendar :global([data-level="1"]) { background-color: #6cfc05 !important; }
    .calendar :global([data-level="2"]) { background-color: #54c403 !important; }
    .calendar :global([data-level="3"]) { background-color: #419b01 !important; }
    .calendar :global([data-level="4"]) { background-color: #357c02 !important; }
    .calendar :global(.ContributionCalendar-day) {border-radius: 5px;}

    .calendar { min-height: 0; padding-bottom: 0; margin-bottom: 0; }
</style>

<section class = "flex flex-col h-65 w-3xl justify-center p-4 gap-0 borders">

    <div class = "h-full w-full">
        <p class ="text-2xl">>CONTRIBUTIONS_</p>
        <div class = "calendar font-bold ">
        </div>
    </div>
    <div class ="h-full w-full">
        <p class ="text-2xl">>LANGUAGES_</p>
        <div class="h-xl w-full"></div>
    </div>
</section>
