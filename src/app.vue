<template>
  <div class="app box">
    <aside class="menu drawer">
      <p class="menu-label">General</p>
      <ul class="menu-list">
      <li><a>
        <input type="checkbox" v-model="system_checked"> System </input> <br>
      </a></li>
      <li><a>
        <input type="checkbox" v-model="lan_checked"> LAN </input> <br>
      </a></li>
      <li><a>
        <input type="checkbox" v-model="wan_checked"> WAN </input> <br>
      </a></li>
      <li><a>
        <input type="checkbox" v-model="recent_network_events_checked"> Recent network events </input> <br>
      </a></li>
      <li><a>
        <input type="checkbox" v-model="recent_system_events_checked"> Recent system events </input> <br>
      </a></li>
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
