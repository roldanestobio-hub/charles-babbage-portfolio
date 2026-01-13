
<script setup>

    import ProjectCard from './ProjectCard.vue';

    import projects from '../data/projects.json';

    import {computed} from 'vue';

    const chunkSize = 3;

    const chunkedProject = computed(() => {

        const chunks = [];

        for(let i = 0; i < projects.length; i += chunkSize) {

            chunks.push(projects.slice(i, i + chunkSize));
        }

        return chunks;
    })

</script>

<template>
    <!-- My Projects -->
    <section class="pb-5" id="projects">
        <h1 class="mt-5 mb-5 pb-4 text-center">My Projects</h1>

        <!-- Nested Loop -->
        <!-- [[1,2,3], [4,5,6],[7,8,9]] -->

        <div
        v-for="(group, index) in chunkedProject"
        :key="index"
        class="card-deck my-5 justify-content-center"
        >
            
        <ProjectCard 
        v-for="project in group"
        :key="project._id"
        :project="project"
        />

        </div>

    </section>
</template>