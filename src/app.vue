<template>
  <div class="app">
    <div class="drawer">
      Drawer
    </div>
    
    <div class="content flexbox">
      Content
    </div>
  </div>
</template>

<script>
// import Card from './card.vue';


export default {
  name: 'App',
//   components: {
//     card: Card,
//   },
  data() {
    return {
    };
  },
  
  props: {
  },
  computed: {
  },
  methods: {
  }
};
</script>

<style>
.app {
  display: flex;
  background-color: lightcoral;
  width: 100%;
  height: 100%;
  padding: 0;
}

.drawer {
  width: 200px;
  height: 100%;
  background-color: lightgreen;
  margin: 0;
}

.content {
  height: 100%;
  flex: 1;
  background-color: lightblue;
  margin: 0;
}

.flexbox {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
</style>
