<script>
    import "../routes/layout.css";

    let {project, onclose} = $props();

</script>

<div class = "flex z-1 w-full h-full fixed top-0 justify-center items-center">
    <div class = "flex z-1 w-full h-full fixed top-0 justify-center items-center bg-neutral-950 opacity-50" onclick = {onclose}>
    </div>


    <!-- main -->
    <div class = "flex flex-col z-2 w-sm lg:w-xl inset-y-[20%] lg:inset-y-[7%] items-center fixed borders">
        <!-- Title -->
        <div class = "flex flex-row w-full h-md text-lg font-bold justify-between items-center px-2 py-1">
            <p>> {project.Title}</p>
            <button class = "bg-[var(--dark)] text-[var(--foreground)] items-center text-sm px-2 rounded-full" onclick ={onclose}>close ✕</button>
        </div>

        <img class = "aspect-video object-cover" src = {project.Img} alt = {project.Title}>

        <!-- Status bar thingy -->
        <div class = "flex flex-row self-stretch h-md text-[12px] lg:text-[14px] justify-center items-center rounded-full bg-[var(--dark)] gap-4 mx-2 mt-2">
            <div class = "flex flex-row gap-2 items-center">
                {#if project.Repo === ""}
                    <p class = "text-neutral-400">[repo link]</p>
                    <div class = "h-2.5 w-2.5 rounded-full bg-neutral-400"></div>
                {:else}
                    <a class = "text-[var(--foreground)]"  target = "_blank" rel = "noopener noreferrer" href ={project.Repo}>[repo link]</a>
                    <div class = "h-2.5 w-2.5 rounded-full bg-lime-400"></div>
                {/if}
            </div>
            <div class = "flex flex-row gap-2 items-center">
                {#if project.Site === ""}
                    <p class = "text-neutral-400">[live site]</p>
                    <div class = "h-2.5 w-2.5 rounded-full bg-neutral-400"></div>
                {:else}
                    <a class = "text-[var(--foreground)]" target = "_blank" rel = "noopener noreferrer"  href ={project.Site}>[live site]</a>
                    <div class = "h-2.5 w-2.5 rounded-full bg-lime-400"></div>
                {/if}
            </div>
            <div class = "flex flex-row gap-2 items-center">
                {#if project.Docs === ""}
                    <p class = "text-neutral-400">[documentation]</p>
                    <div class = "h-2.5 w-2.5 rounded-full bg-neutral-400"></div>
                {:else}
                    <a class = "text-[var(--foreground)]" target = "_blank" rel = "noopener noreferrer" href ={project.Docs}>[documentation]</a>
                    <div class = "h-2.5 w-2.5 rounded-full bg-lime-400"></div>
                {/if}

            </div>
        </div>

        <p class = "text-justify px-4 mt-3">{project.Desc}</p>

        <div class = "flex flex-row flex-1 w-full items-end text-sm justify-start gap-2 p-2">
            {#each project.Tech as tech, i}
                <p class = "bg-[var(--dark)] rounded-sm font-bold text-[var(--foreground)] px-1">
                    {tech}
                </p>
            {/each}
        </div>

    </div>

</div>

