
<script>
    let {project, onclick } = $props();
</script>

<div class = "borders" {onclick}>
    <div class = "flex flex-row justify-between items-center p-2">
        <p class = "text-sm font-bold"> > {project.Title}</p>
        <div class = "flex flex-row text-sm font-bold rounded-full bg-[var(--dark)] text-[var(--foreground)] items-center px-2 gap-1">
            <p>LIVE</p>
            <div class = "h-3 w-3 rounded-full {project.Repo === '' ? 'bg-neutral-400' : 'bg-lime-400'}"></div>
        </div>
    </div>

    <img class = "aspect-video object-cover" src ={project.Img} alt = {project.Title}>
    <div class ="text-sm text-justify p-2">
        <p class = "line-clamp-4 mask-b-from-60% mask-b-to-100%">{project.Desc.slice(0, 150)}</p>
        <p>[READ MORE]</p>
    </div>

    <div class = "flex flex-row text-xs gap-2 p-2">
        {#each project.Tech as tech, i}
            <p class = "bg-[var(--dark)] rounded-sm font-bold text-[var(--foreground)] px-1">
                {tech}
            </p>
        {/each}
    </div>
</div>
