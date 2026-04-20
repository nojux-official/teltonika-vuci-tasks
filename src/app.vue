<template>
  <div class="app">
    
    <Drawer
      :checkedCards="checkedCards"
      :cardOrder="cardOrder"
      @update:systemChecked="systemChecked = $event"
      @update:lanChecked="lanChecked = $event"
      @update:wanChecked="wanChecked = $event"
      @update:recentNetworkEventsChecked="recentNetworkEventsChecked = $event"
      @update:recentSystemEventsChecked="recentSystemEventsChecked = $event"
    ></Drawer>
    <draggable
      class="content flexbox"
      :list="cardOrder"
      v-bind="dragOptions"
      @start="drag = true"
      @end="dragEnd"
    >
      <Card
        v-for="cardKey in cardOrder"
        v-show="getCardVisibility(cardKey)"
        :key="cardKey"
        :title="getCardTitle(cardKey)"
        :items="getCardItems(cardKey)"
        @message="messageError"
      ></Card>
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
      cardOrder: [
      ],
      systemItems: [

      ],
      lanItems: [

      ],
      wanItems: [
      ],
      recentNetworkEvents: [
      ],
      recentSystemEvents: [
      ],

      systemChecked: true,
      lanChecked: true,
      wanChecked: true,
      recentNetworkEventsChecked: true,
      recentSystemEventsChecked: true,
      
    };
  },
  
  props: {
  },
  computed: {
    dragOptions() {
      return {
        animation: 200,
      };
    },

    checkedCards() {
      return {
        systemChecked: this.systemChecked,
        lanChecked: this.lanChecked,
        wanChecked: this.wanChecked,
        recentNetworkEventsChecked: this.recentNetworkEventsChecked,
        recentSystemEventsChecked: this.recentSystemEventsChecked
      };
    }
  },
  watch: {
    systemChecked(newVal) {
      this.saveCheckedStates();
    },
    lanChecked(newVal) {
      this.saveCheckedStates();
    },
    wanChecked(newVal) {
      this.saveCheckedStates();
    },
    recentNetworkEventsChecked(newVal) {
      this.saveCheckedStates();
    },
    recentSystemEventsChecked(newVal) {
      this.saveCheckedStates();
    }
  },
  mounted() {
    document.documentElement.setAttribute('lang', 'en');
    document.documentElement.setAttribute('data-theme', 'light');

    this.loadCheckedStates();
    this.loadCardOrder();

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

    dragEnd() {
      this.drag = false;
      this.saveCardOrder();
    },


    async loadCheckedStates() {
      await this.$uci.load('vuci_overview_task');
      const systemChecked = await this.$uci.get('vuci_overview_task', 'checked_cards', 'systemChecked');
      const lanChecked = await this.$uci.get('vuci_overview_task', 'checked_cards', 'lanChecked');
      const wanChecked = await this.$uci.get('vuci_overview_task', 'checked_cards', 'wanChecked');
      const recentNetworkEventsChecked = await this.$uci.get('vuci_overview_task', 'checked_cards', 'recentNetworkEventsChecked');
      const recentSystemEventsChecked = await this.$uci.get('vuci_overview_task', 'checked_cards', 'recentSystemEventsChecked');

      this.systemChecked = systemChecked !== 'false';
      this.lanChecked = lanChecked !== 'false';
      this.wanChecked = wanChecked !== 'false';
      this.recentNetworkEventsChecked = recentNetworkEventsChecked !== 'false';
      this.recentSystemEventsChecked = recentSystemEventsChecked !== 'false';
    },

    async saveCheckedStates() {
      this.$spin()  

      await this.$uci.load('vuci_overview_task');
      await this.$uci.add('vuci_overview_task', 'overview', 'checked_cards');
      await this.$uci.set('vuci_overview_task', 'checked_cards', 'systemChecked', this.systemChecked.toString());  
      await this.$uci.set('vuci_overview_task', 'checked_cards', 'lanChecked', this.lanChecked.toString());  
      await this.$uci.set('vuci_overview_task', 'checked_cards', 'wanChecked', this.wanChecked.toString());  
      await this.$uci.set('vuci_overview_task', 'checked_cards', 'recentNetworkEventsChecked', this.recentNetworkEventsChecked.toString());  
      await this.$uci.set('vuci_overview_task', 'checked_cards', 'recentSystemEventsChecked', this.recentSystemEventsChecked.toString());  
      

      await this.$uci.save();
      await this.$uci.apply();

      this.$spin(false) 
    },

    async loadCardOrder() {
      this.$spin()
      
      await this.$uci.load('vuci_overview_task');

      const storedOrder = await this.$uci.get('vuci_overview_task', 'card_order', 'order');

      if (!storedOrder) {
        this.cardOrder = [
          'system',
          'lan',
          'wan',
          'recentNetworkEvents',
          'recentSystemEvents',
        ];
      } else {
        this.cardOrder = storedOrder;
        
        if(this.cardOrder.includes('system') === false) this.cardOrder.unshift('system');
        if(this.cardOrder.includes('lan') === false) this.cardOrder.unshift('lan');
        if(this.cardOrder.includes('wan') === false) this.cardOrder.unshift('wan');
        if(this.cardOrder.includes('recentNetworkEvents') === false) this.cardOrder.unshift('recentNetworkEvents');
        if(this.cardOrder.includes('recentSystemEvents') === false) this.cardOrder.unshift('recentSystemEvents');
      }

      this.$spin(false)
      
    },
    async saveCardOrder() {
      this.$spin()  

      await this.$uci.load('vuci_overview_task');
      await this.$uci.add('vuci_overview_task', 'overview', 'card_order');
      await this.$uci.set('vuci_overview_task', 'card_order', 'order', this.cardOrder);  

      await this.$uci.save();
      await this.$uci.apply();

      this.$spin(false) 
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
      
    const cpu_percent = cpuPercentage;
    const localtime_format = new Date(localtime * 1000).toLocaleString('lt');  
    const uptime_format = '%t'.format(uptime);
    const memory_percent = Math.floor(((memory.total - memory.free) / memory.total) * 100);  
    
    console.log('diskInfo.root:', diskInfo.root);
    const total = Math.abs(diskInfo.root.total);
    const used = Math.abs(diskInfo.root.used);
    const flash_percent = Math.floor((used / total) * 100);
    const firmware_version = release.revision;
    

    console.log('Fetched system data:', { hostname, model, system, release, kernel, localtime, uptime, memory });

    this.systemItems = [
      { id: 1, type: 'bar', place: 'head', label: 'CPU Usage', value: cpu_percent, render: (item) => `CPU load: (${item.value}%)` },
      { id: 2, type: 'text', label: 'ROUTER UPTIME', value: uptime_format, render: (item) => `${item.value}` },
      { id: 3, type: 'text', label: 'LOCAL DEVICE TIME', value: localtime_format, render: (item) => `${item.value}` },
      { id: 4, type: 'bar', label: 'MEMORY USAGE', skip_break: true, value: memory_percent, render: (item) => `RAM: ${item.value}%` },
      { id: 5, type: 'bar', label: '', value: flash_percent, render: (item) => `FLASH: ${item.value}%` },
      { id: 6, type: 'text', label: 'FIRMWARE VERSION', value: firmware_version, render: (item) => `${item.value}` }
    ];
    },

    async fetchLanData() {
      await this.$network.load();
      const networkData = await this.$network.getInterfaces()

      console.log('Fetched network interfaces:', networkData);

      const lanInterface = networkData.find(iface => iface.name === 'lan').status.interface || 'Unknown';
      const lanIpData = networkData.find(iface => iface.name === 'lan').status['ipv4-address'];
      const lanIP = (lanIpData && lanIpData.length > 0) ? lanIpData[0].address : 'Unknown';
      const lanMask = (lanIpData && lanIpData.length > 0) ? lanIpData[0].mask : 'Unknown';
      const lanDevice = networkData.find(iface => iface.name === 'lan').status.device || 'Unknown';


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
    },

    messageError(text) {
      this.$message.error(text);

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
