<template>
  <div class="app box">
    
    <Drawer
      @update:systemChecked="systemChecked = $event"
      @update:lanChecked="lanChecked = $event"
      @update:wanChecked="wanChecked = $event"
      @update:recentNetworkEventsChecked="recentNetworkEventsChecked = $event"
      @update:recentSystemEventsChecked="recentSystemEventsChecked = $event"
    ></Drawer>
    <div class="content flexbox container">
      <Card :title="'SYSTEM'" :items="systemItems" v-show="systemChecked"></Card>
      <Card :title="'LAN'" :items="lanItems" v-show="lanChecked"></Card>
      <Card :title="'WAN'" :items="wanItems" v-show="wanChecked"></Card>
      <Card :title="'RECENT NETWORK EVENTS'" :items="recentNetworkEvents" v-show="recentNetworkEventsChecked"></Card>
      <Card :title="'RECENT SYSTEM EVENTS'" :items="recentSystemEvents" v-show="recentSystemEventsChecked"></Card>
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
        { id: 2, type: 'text', label: 'ROUTER UPTIME', value: '5 days', render: (item) => `Uptime: ${item.value}` },
        { id: 3, type: 'text', label: 'LOCAL DEVICE TIME', value: new Date().toLocaleTimeString(), render: (item) => `Local Time: ${item.value}` },
        { id: 4, type: 'bar', label: 'MEMORY USAGE', value: '60', render: (item) => `RAM: ${item.value}%` },
        { id: 5, type: 'bar', label: '', value: '40', render: (item) => `FLASH: ${item.value}%` },
        { id: 6, type: 'text', label: 'FIRMWARE VERSION', value: '1.0.0', render: (item) => `Firmware Version: ${item.value}` }
      ],
      lanItems: [
        { id: 1, type: 'text', label: 'TYPE', value: 'LAN', render: (item) => `${item.value}` },
        { id: 2, type: 'text', label: 'LAN IP', value: '192.168.1.1', render: (item) => `LAN IP: ${item.value}` }
      ],
      wanItems: [
        { id: 1, type: 'text', label: 'TYPE', value: 'WAN', render: (item) => `${item.value}` },
        { id: 2, type: 'text', label: 'WAN IP', value: '192.165.10.5', render: (item) => `WAN IP: ${item.value}` }
      ],
      recentNetworkEvents: [
        { id: 1, type: 'text', label: new Date().toLocaleString('lt'), value: 'Device connected to LAN', render: (item) => `${item.value}` }
      ],
      recentSystemEvents: [
        { id: 1, type: 'text', label: new Date().toLocaleString('lt'), value: 'System rebooted', render: (item) => `${item.value}` } 
      ],

      systemChecked: true,
      lanChecked: true,
      wanChecked: true,
      recentNetworkEventsChecked: true,
      recentSystemEventsChecked: true,
      
      cpu_percent: 0,
      uptime: 0,
      localtime: new Date(),
      memory_percent: 0,
      flash_percent: 0
    };
  },
  
  props: {
  },
  computed: {
  

  },
  mounted() {
    this.fetchSystemData();
  },
  methods: {

    valueRenderer(item) {
      return item.value;
    },

    fetchSystemData(){
      const { hostname, model, system, release, kernel, localtime, uptime, memory } = this.$System.getInfo();
      this.uptime = uptime;
      this.localtime = localtime;
      this.memory_percent = memory.percent;
      this.flash_percent = memory.flash_percent;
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
