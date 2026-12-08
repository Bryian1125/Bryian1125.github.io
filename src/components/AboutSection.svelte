<script lang="ts">
import "../routes/layout.css";
import { onMount } from "svelte";
import GithubCalendar from "github-calendar";
import "github-calendar/dist/github-calendar-responsive.css";

onMount(() => GithubCalendar(".calendar", "bryian1125", { responsive: true }))
</script>

<style>

.calendar :global(table) {
    width: 100%;
    height: 100%;
    table-layout: fixed;
    border-collapse: separate;
    border-spacing: 1px;
}
.calendar :global(td) {
    height: calc(100cqw / 58)
}

.calendar :global(.contrib-column) {
    display: none;
}
.calendar :global(.sr-only) {
    display: none;
}
.calendar :global(.float-right) {
    display: none;
}
.calendar :global(a[href^="#year-link"]) {
    display: none;
}
.calendar :global(*) {
    font-family: "Roboto Mono",
    monospace !important;
}
.calendar :global([data-level="0"]) {
    background-color: #bfbfbf !important;
}
.calendar :global([data-level="1"]) {
    background-color: #7ccf00 !important;
}
.calendar :global([data-level="2"]) {
    background-color: #5ea500 !important;
}
.calendar :global([data-level="3"]) {
    background-color: #497d00 !important;
}
.calendar :global([data-level="4"]) {
    background-color: #3c6300 !important;
}
.calendar :global(.ContributionCalendar-day) {
    border-radius: 5px;
}
.calendar {
    min-height: 0;
    padding-bottom: 0;
    margin-bottom: 0;
}
</style>

<section class = "@container flex flex-col w-full justify-center p-2 gap-0 borders aspect-[4.5/1]">

    <div class = "h-full w-full pb-2">
        <div class = "flex flex-row justify-between items-center">
            <p class ="text-md font-bold">>GITHUB STATS</p>
            <a class ="text-md font-bold" href = "https://github.com/Bryian1125" target="_blank" rel="noopener noreferrer">[PROFILE]</a>
        </div>
        <div class = "calendar font-bold"></div>
    </div>
</section>
