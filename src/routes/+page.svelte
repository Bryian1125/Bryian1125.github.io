<script>
    import HeroBanner from "../components/HeroBanner.svelte";
    import AboutSection from "../components/AboutSection.svelte";
    import ProjectsHeader from "../components/ProjectsHeader.svelte";
    import ProjectContainer from "../components/ProjectContainer.svelte";
    import OpenProject from "../components/OpenProject.svelte";

    import projData from "../data/projects.json"

    import { onMount } from "svelte";
    import "../routes/layout.css";

    let projects = $state(projData);
    let selectedProj = $state();
    let visible = $state(false);
</script>

<HeroBanner />
<AboutSection />
<ProjectsHeader />
<div class = "grid grid-cols-3 w-full gap-3 mb-10">
    {#each projects as project, i}
        <ProjectContainer
            project = {project}
            onclick = {() => (selectedProj = project, visible = !visible)}
        />
    {/each}
</div>

{#if visible}
    <OpenProject
        project = {selectedProj}
        onclose = {() => visible = false}
    />
{/if}
