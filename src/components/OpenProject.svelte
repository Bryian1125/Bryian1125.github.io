<script>
    import "../routes/layout.css";

    let {project, onclose} = $props();

</script>

<div class = "flex z-1 w-full h-full fixed top-0 justify-center items-center">
    <div class = "flex z-1 w-full h-full fixed top-0 justify-center items-center bg-neutral-950 opacity-50">
    </div>


    <!-- main -->
    <div class = "flex flex-col z-2 inset-x-[30%] inset-y-[5%] items-center fixed borders">
        <!-- Title -->
        <div class = "flex flex-row w-full h-md text-lg font-bold justify-between items-center px-2 py-1">
            <p>{project.Title}</p>
            <button class = "bg-[var(--dark)] text-[var(--foreground)] items-center text-sm px-2 rounded-full" onclick ={onclose}>close ✕</button>
        </div>

        <img class = "aspect-video object-cover" src = {project.Img}>

        <!-- Status bar thingy -->
        <div class = "flex flex-row self-stretch h-md text-sm justify-center items-center rounded-full bg-[var(--dark)] text-[var(--foreground)] gap-4 mx-2 mt-2">
            <div class = "flex flex-row gap-2 items-center">
                repo link
                <div class = "h-2.5 w-2.5 {project.Repo === '' ? 'bg-neutral-400' : 'bg-neutral-400'} rounded-full"></div>
            </div>
            <div class = "flex flex-row gap-2 items-center">
                live site
                <div class = "h-2.5 w-2.5 {project.Site === '' ? 'bg-neutral-400' : 'bg-lime-500'} rounded-full"></div>
            </div>
            <div class = "flex flex-row gap-2 items-center">
                documentation
                <div class = "h-2.5 w-2.5 {project.Docs === '' ? 'bg-neutral-400' : 'bg-lime-500'} rounded-full"></div>
            </div>
        </div>

        <p class = "text-justify px-4 mt-3">{project.Desc}</p>
    </div>

</div>

