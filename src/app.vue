<template>
  <div class="app box">
    
    <Drawer></Drawer>
    <div class="content flexbox container">
      <Card :title="'System Information'" :items="systemItems"></Card>
      <Card :title="'Lan'" :items="lanItems"></Card>
      <Card :title="'Wan'" :items="wanItems"></Card>
      <Card :title="'Recent Network Events'" :items="recentNetworkEvents"></Card>
      <Card :title="'Recent System Events'" :items="recentSystemEvents"></Card>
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
        { id: 1, type: 'bar', place: 'head', label: 'CPU Usage', value: '80', render: (item) => `CPU load: (${item.value}%)` },
        { id: 2, type: 'text', label: 'Uptime', value: '5 days', render: (item) => `Uptime: ${item.value}` },
        { id: 3, type: 'text', label: 'Local Time', value: new Date().toLocaleTimeString(), render: (item) => `Local Time: ${item.value}` },
        { id: 4, type: 'bar', label: 'Memory Usage', value: '60', render: (item) => `Memory Usage: ${item.value}%` },
        { id: 5, type: 'bar', label: 'Flash usage', value: '40', render: (item) => `Flash Usage: ${item.value}%` },
        { id: 6, type: 'text', label: 'Firmware Version', value: '1.0.0', render: (item) => `Firmware Version: ${item.value}` }
      ],
      lanItems: [
        { id: 1, type: 'text', label: 'LAN IP', value: '192.168.1.1', render: (item) => `LAN IP: ${item.value}` }
      ],
      wanItems: [
        { id: 1, type: 'text', label: 'WAN IP', value: '192.165.10.5', render: (item) => `WAN IP: ${item.value}` }
      ],
      recentNetworkEvents: [
        { id: 1, type: 'text', datetime: new Date(), event_description: 'Device connected to LAN', render: (item) => `${item.datetime.toLocaleString()}: ${item.event_description}` }
      ],
      recentSystemEvents: [
        { id: 1, type: 'text', datetime: new Date(), event_description: 'System rebooted', render: (item) => `${item.datetime.toLocaleString()}: ${item.event_description}` } 
      ]
      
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

  /* background-color: rgb(222, 222, 190); */
}

.flexbox {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  gap: 10px;
}
</style>
