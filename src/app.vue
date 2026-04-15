<template>
  <div class="app">
    
    <Drawer
      @update:systemChecked="systemChecked = $event"
      @update:lanChecked="lanChecked = $event"
      @update:wanChecked="wanChecked = $event"
      @update:recentNetworkEventsChecked="recentNetworkEventsChecked = $event"
      @update:recentSystemEventsChecked="recentSystemEventsChecked = $event"
    ></Drawer>
    <draggable
      class="content flexbox"
      v-model="cardOrder"
      v-bind="dragOptions"
      @start="drag = true"
      @end="drag = false"
    >
      <transition-group type="transition" :name="!drag ? 'card-flip' : null">
        <Card
          v-for="cardKey in cardOrder"
          v-show="getCardVisibility(cardKey)"
          :key="cardKey"
          :title="getCardTitle(cardKey)"
          :items="getCardItems(cardKey)"
        ></Card>
      </transition-group>
    </draggable>
  </div>
</template>

<script>
import Card from './card.vue';
import Drawer from './drawer.vue';
import draggable from 'vuedraggable';

export default {
  name: 'App',
  components: {
    Drawer,
    Card,
    draggable
  },
  data() {
    return {
      drag: false,
      cardOrder: ['system', 'lan', 'wan', 'recentNetworkEvents', 'recentSystemEvents'],
      systemItems: [
        { id: 1, type: 'bar', place: 'head', label: 'CPU Usage', value: '0', render: (item) => `CPU load: (${item.value}%)` },
        { id: 2, type: 'text', label: 'ROUTER UPTIME', value: '5 days', render: (item) => `Uptime: ${item.value}` },
        { id: 3, type: 'text', label: 'LOCAL DEVICE TIME', value: new Date().toLocaleTimeString(), render: (item) => `Local Time: ${item.value}` },
        { id: 4, type: 'bar', label: 'MEMORY USAGE', value: '60', render: (item) => `RAM: ${item.value}%` },
        { id: 5, type: 'bar', label: '', value: '40', render: (item) => `FLASH: ${item.value}%` },
        { id: 6, type: 'text', label: 'FIRMWARE VERSION', value: '1.0.0', render: (item) => `Firmware Version: ${item.value}` }
      ],
      lanItems: [
        { id: 1, type: 'text', label: 'TYPE', value: 'Wired (br-lan)', render: (item) => `${item.value}` },
        { id: 2, type: 'text', label: 'LAN IP', value: '192.168.1.1', render: (item) => `LAN IP: ${item.value}` }
      ],
      wanItems: [
        { id: 1, type: 'text', label: 'TYPE', value: 'Wired (eth0)', render: (item) => `${item.value}` },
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
      flash_percent: 0,
      firmware_version: '',
      lastCPUTime: null,
    };
  },
  
  props: {
  },
  computed: {
    dragOptions() {
      return {
        animation: 200,
        group: 'cards',
        disabled: false,
        ghostClass: 'ghost'
      };
    }
  },
  mounted() {
    this.fetchSystemData();

    this.fetchNetworkEvents();
    this.fetchSystemEvents();

    this.fetchLanData();
    this.fetchWanData();

    setInterval(() => {
      this.fetchSystemData();
    }, 5000);

  },
  methods: {

    getCardTitle(cardKey) {
      const titles = {
        system: 'SYSTEM',
        lan: 'LAN',
        wan: 'WAN',
        recentNetworkEvents: 'RECENT NETWORK EVENTS',
        recentSystemEvents: 'RECENT SYSTEM EVENTS'
      };
      return titles[cardKey] || cardKey;
    },

    getCardItems(cardKey) {
      const itemsMap = {
        system: this.systemItems,
        lan: this.lanItems,
        wan: this.wanItems,
        recentNetworkEvents: this.recentNetworkEvents,
        recentSystemEvents: this.recentSystemEvents
      };
      return itemsMap[cardKey] || [];
    },

    getCardVisibility(cardKey) {
      const visibilityMap = {
        system: this.systemChecked,
        lan: this.lanChecked,
        wan: this.wanChecked,
        recentNetworkEvents: this.recentNetworkEventsChecked,
        recentSystemEvents: this.recentSystemEventsChecked
      };
      return visibilityMap[cardKey];
    },

    valueRenderer(item) {
      return item.value;
    },

   async fetchSystemData() {  
    
    const { hostname, model, system, release, kernel, localtime, uptime, memory } = await this.$system.getInfo();  
      
    const cpuTimes = await this.$rpc.call('system', 'cpu_time');  
    let cpuPercentage = 0;  
      
    if (this.lastCPUTime) {  
      const idle1 = this.lastCPUTime[3];  
      const idle2 = cpuTimes[3];  
        
      let total1 = 0;  
      let total2 = 0;  
        
      this.lastCPUTime.forEach(t => { total1 += t; });  
      cpuTimes.forEach(t => { total2 += t; });  
        
      cpuPercentage = Math.floor(((total2 - total1 - (idle2 - idle1)) / (total2 - total1)) * 100);  
    }  
      
      
    const diskInfo = await this.$system.getDiskInfo();  
      
    this.cpu_percent = cpuPercentage;  
    this.uptime = '%t'.format(uptime);  
    this.localtime = new Date(localtime * 1000).toLocaleString('lt');  
    this.memory_percent = Math.floor(((memory.total - memory.free) / memory.total) * 100);  
    
    console.log('diskInfo.root:', diskInfo.root);
    const total = Math.abs(diskInfo.root.total);
    const used = Math.abs(diskInfo.root.used);
    this.flash_percent = Math.floor((used / total) * 100);  
    this.firmware_version = release.revision;  
    this.lastCPUTime = cpuTimes;

    console.log('Fetched system data:', { hostname, model, system, release, kernel, localtime, uptime, memory });

    this.systemItems = [
      { id: 1, type: 'bar', place: 'head', label: 'CPU Usage', value: this.cpu_percent, render: (item) => `CPU load: (${item.value}%)` },
      { id: 2, type: 'text', label: 'ROUTER UPTIME', value: this.uptime, render: (item) => `${item.value}` },
      { id: 3, type: 'text', label: 'LOCAL DEVICE TIME', value: this.localtime, render: (item) => `${item.value}` },
      { id: 4, type: 'bar', label: 'MEMORY USAGE', skip_break: true, value: this.memory_percent, render: (item) => `RAM: ${item.value}%` },
      { id: 5, type: 'bar', label: '', value: this.flash_percent, render: (item) => `FLASH: ${item.value}%` },
      { id: 6, type: 'text', label: 'FIRMWARE VERSION', value: this.firmware_version, render: (item) => `${item.value}` }
    ];
    },

    async fetchLanData() {
      await this.$network.load();
      const networkData = await this.$network.getInterfaces()

      // console.log('Fetched LAN data:', lanInfo);
      console.log('Fetched network interfaces:', networkData);
      // const deb = networkData.find(iface => iface.name === 'lan');
      // console.log('LAN interface (br-lan):', deb);

      const lanInterface = networkData.find(iface => iface.name === 'lan').status.interface || 'Unknown';
      const lanIpData = networkData.find(iface => iface.name === 'lan').status['ipv4-address'];
      const lanIP = (lanIpData && lanIpData.length > 0) ? lanIpData[0].address : 'Unknown';
      const lanMask = (lanIpData && lanIpData.length > 0) ? lanIpData[0].mask : 'Unknown';
      const lanDevice = networkData.find(iface => iface.name === 'lan').status.device || 'Unknown';

      // console.log('LAN Interface:', lanIP);

      this.lanItems = [
        { id: 1, type: 'text', label: 'TYPE', value: `${lanInterface} (${lanDevice})`, render: (item) => `${item.value}` },
        { id: 2, type: 'text', label: 'LAN IP', value: lanIP, mask: lanMask, render: (item) => `${item.value}/${item.mask}` },
      ];
    },

    async fetchWanData() {
      await this.$network.load();
      const networkData = await this.$network.getInterfaces()
      
      const deb = networkData.find(iface => iface.name === 'wan');
      console.log('WAN interface:', deb);


      const wanInterface = networkData.find(iface => iface.name === 'wan').status.interface || 'Unknown';
      const wanIpData = networkData.find(iface => iface.name === 'wan').status['ipv4-address'];
      const wanIP = (wanIpData && wanIpData.length > 0) ? wanIpData[0].address : 'Unknown';
      const wanMask = (wanIpData && wanIpData.length > 0) ? wanIpData[0].mask : 'Unknown';
      const wanDevice = networkData.find(iface => iface.name === 'wan').status.device || 'Unknown';

      this.wanItems = [
        { id: 1, type: 'text', label: 'TYPE', value: `${wanInterface} (${wanDevice})`, render: (item) => `${item.value}` },
        { id: 2, type: 'text', label: 'WAN IP', value: wanIP, mask: wanMask, render: (item) => `${item.value}/${item.mask}` },
      ];

    },

    async fetchNetworkEvents(){
      const events = await this.$log.get({
        table: 'NETWORK',
        limit: 5,
        order: 'DESC'
      })

      console.log('Fetched network events:', events);

      this.recentNetworkEvents = events.log.map(event => ({
        label: new Date(event.TIME * 1000).toLocaleString('lt'),
        value: event.TEXT,
        render: (item) => `${item.value}`
      })); 

      // console.log('Formatted recent network events:', this.recentNetworkEvents);
    },

    async fetchSystemEvents(){
      const events = await this.$log.get({   
        table: 'SYSTEM',   
        limit: 5,   
      })

      console.log('Fetched system events:', events);

      this.recentSystemEvents = events.log.map(event => ({
        label: new Date(event.TIME * 1000).toLocaleString('lt'),
        value: event.TEXT,
        render: (item) => `${item.value}`
      })); 
      // console.log('Formatted recent system events:', this.recentSystemEvents);
    }
  }
};
</script>

<style>
@import "https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css";

.app {
  display: flex;
  width: 100%;
  height: max-content;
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
  align-content: flex-start;
  align-items: normal;
  gap: 10px;
}

.card-flip-move {
  transition: transform 0.5s;
}

.ghost {
  opacity: 0.5;
  background: #c8ebfb;
}
</style>
