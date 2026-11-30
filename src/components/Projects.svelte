<script>
    import { onMount } from "svelte";
    import "../routes/layout.css";

    let projects = $state([]);

    onMount(async() => {
        const response  = await fetch("../src/data/projects.json");
        projects = await response.json();
    });

    $effect(() => {console.log(projects)});
</script>



<pre class = "text-xs leading-[1.1] mb-10">
██████╗ ██████╗  ██████╗      ██╗███████╗ ██████╗████████╗███████╗
██╔══██╗██╔══██╗██╔═══██╗     ██║██╔════╝██╔════╝╚══██╔══╝██╔════╝
██████╔╝██████╔╝██║   ██║     ██║█████╗  ██║        ██║   ███████╗
██╔═══╝ ██╔══██╗██║   ██║██   ██║██╔══╝  ██║        ██║   ╚════██║
██║     ██║  ██║╚██████╔╝╚█████╔╝███████╗╚██████╗   ██║   ███████║
╚═╝     ╚═╝  ╚═╝ ╚═════╝  ╚════╝ ╚══════╝ ╚═════╝   ╚═╝   ╚══════╝
</pre>
<div class = "grid grid-cols-3 w-full gap-3 mb-10">
    {#each projects as project, i}
        <div class = "borders">
            <div class = "flex flex-row justify-between items-center p-2">
                <p class = "text-sm font-bold">{project.Title}</p>
                <a class = "flex flex-row text-sm font-bold rounded-full bg-[var(--dark)] text-[var(--foreground)] items-center px-2 gap-1" rel = "noopener noreferrer" target="_blank" href ={project.Url}>
                    <p>{project.Type === 'OS' ? 'SOURCE' : 'SITE'}</p>
                    <div class = "h-3 w-3 rounded-full {project.Type === 'OS' ? 'bg-lime-400' : 'bg-orange-400'}"></div>
                </a>
            </div>

            <img class = "aspect-video object-cover" src ={project.Img}>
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
    {/each}
</div>
