<template>
  <div class="app box">
    
    <aside class="menu drawer">
      <p class="menu-label">General</p>
      <ul class="menu-list">
      <li><label>
        <input type="checkbox" id="system_check" v-model="system_checked"> <span>System</span>
      </label></li>
      <li><label>
        <input type="checkbox" id="lan_check" v-model="lan_checked"> <span>LAN</span>
      </label></li>
      <li><label>
        <input type="checkbox" id="wan_check" v-model="wan_checked"> <span>WAN</span>
      </label></li>
      <li><label>
        <input type="checkbox" id="recent_network_check" v-model="recent_network_events_checked"> <span>Recent network events</span>
      </label></li>
      <li><label>
        <input type="checkbox" id="recent_system_check" v-model="recent_system_events_checked"> <span>Recent system events</span>
      </label></li>
    </ul>
    </aside>
    <div class="content flexbox box">
      Content

      <progress class="progress is-big is-dark" max="100">45%</progress>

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
      system_checked: true,
      lan_checked: true,
      wan_checked: true,
      recent_network_events_checked: true,
      recent_system_events_checked: true,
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
@import "https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css";

.app {
  display: flex;
  width: 100%;
  height: 100%;
  padding: 0;
}

.drawer {
  margin: 0;
  width: 200px;
  height: 100%;
  background-color: lightblue;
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
