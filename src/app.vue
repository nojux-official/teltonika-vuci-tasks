<template>
  <div class="app box">
    
    <Drawer></Drawer>
    <div class="content flexbox box">
      Content

      <progress class="progress is-big is-dark" max="100">45%</progress>

      <Card :title="'System Information'" :items="systemItems"></Card>
      <!-- <Card :title="'System Information'" :items="systemItems"></Card>
      <Card :title="'System Information'" :items="systemItems"></Card>
      <Card :title="'System Information'" :items="systemItems"></Card>
      <Card :title="'System Information'" :items="systemItems"></Card> -->
    </div>
  </div>
</template>

<script>
import Card from './card.vue';
import Drawer from './drawer.vue';

export default {
  name: 'App',
  components: {
    Drawer,
    Card
  },
  data() {
    return {


      systemItems: [
        { id: 1, label: 'CPU Usage', value: '80', render: (item) => `CPU Usage: ${item.value}%` },
        { id: 2, label: 'Memory Usage', value: '60', render: (item) => `Memory Usage: ${item.value}%` },
        { id: 3, label: 'Uptime', value: '5 days', render: (item) => `Uptime: ${item.value}` },
        { id: 4, label: 'Local Time', value: new Date().toLocaleTimeString(), render: (item) => `Local Time: ${item.value}` },
        { id: 5, label: 'Firmware Version', value: '1.0.0', render: (item) => `Firmware Version: ${item.value}` }
      ],




    };
  },
  
  props: {
  },
  computed: {
  },
  methods: {

    valueRenderer(item) {
      return item.value;
    }
  }
};
</script>

<style>
@import "https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css";

.app {
  display: flex;
  width: 100%;
  height: 100%;
  padding: 0;
}


.content {
  margin: 0;
  height: 100%;
  flex: 1;
  background-color: rgb(222, 222, 190);
}

.flexbox {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
</style>
