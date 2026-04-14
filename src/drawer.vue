<template>
    <aside class="menu drawer">
        <p class="menu-label">Cards</p>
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
</template>

<script>

export default {
  name: 'Drawer',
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

.drawer {
  margin: 0;
  padding: 5px;
  width: fit-content;
  height: 100%;
  flex-shrink: 0;
  /* background-color: lightblue; */
}
</style>