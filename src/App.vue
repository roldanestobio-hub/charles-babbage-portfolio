<script setup>
  import Navbar from './components/Navbar.vue';
  import About from './components/About.vue';
  import Project from './components/Project.vue';
  import Tools from './components/Tools.vue';
  import Contact from './components/Contact.vue'
  import Footer from './components/Footer.vue'
</script>

<template>

  <Navbar />
  <div class="container-fluid">
    <About />
    <Project />
    <Tools />
    <Contact />
  </div>

    <Footer />


</template>