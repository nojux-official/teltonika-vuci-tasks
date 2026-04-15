<template>
    <div class="drawer-wrapper">
      <button class="toggle-btn" @click="toggleDrawer" title="Toggle drawer">☰</button>
      <aside class="menu drawer box" v-show="isOpen">
        <p class="menu-label">Cards</p>
        <ul class="menu-list">
        <li><label>
          <input type="checkbox" id="system_check" v-model="system_checked" @change="$emit('update:systemChecked', $event.target.checked)"> <span>System</span>
        </label></li>
        <li><label>
          <input type="checkbox" id="lan_check" v-model="lan_checked" @change="$emit('update:lanChecked', $event.target.checked)"> <span>LAN</span>
        </label></li>
        <li><label>
          <input type="checkbox" id="wan_check" v-model="wan_checked" @change="$emit('update:wanChecked', $event.target.checked)"> <span>WAN</span>
        </label></li>
        <li><label>
          <input type="checkbox" id="recent_network_check" v-model="recent_network_events_checked" @change="$emit('update:recentNetworkEventsChecked', $event.target.checked)"> <span>Recent network events</span>
        </label></li>
        <li><label>
          <input type="checkbox" id="recent_system_check" v-model="recent_system_events_checked" @change="$emit('update:recentSystemEventsChecked', $event.target.checked)"> <span>Recent system events</span>
        </label></li>
      </ul>
      </aside>
    </div>
</template>

<script>

export default {
  name: 'Drawer',
  props: {
    systemChecked: {
      type: Boolean,
      default: true
    },
    lanChecked: {
      type: Boolean,
      default: true
    },
    wanChecked: {
      type: Boolean,
      default: true
    },
    recentNetworkEventsChecked: {
      type: Boolean,
      default: true
    },
    recentSystemEventsChecked: {
      type: Boolean,
      default: true
    }
  },
  data() {
    return {
      system_checked: this.systemChecked,
      lan_checked: this.lanChecked,
      wan_checked: this.wanChecked,
      recent_network_events_checked: this.recentNetworkEventsChecked,
      recent_system_events_checked: this.recentSystemEventsChecked,
      isOpen: false,
    };
  },
  watch: {
    systemChecked(newVal) {
      this.system_checked = newVal;
    },
    lanChecked(newVal) {
      this.lan_checked = newVal;
    },
    wanChecked(newVal) {
      this.wan_checked = newVal;
    },
    recentNetworkEventsChecked(newVal) {
      this.recent_network_events_checked = newVal;
    },
    recentSystemEventsChecked(newVal) {
      this.recent_system_events_checked = newVal;
    }
  },
  emits: ['update:systemChecked', 'update:lanChecked', 'update:wanChecked', 'update:recentNetworkEventsChecked', 'update:recentSystemEventsChecked'],
  computed: {
  },
  methods: {
    toggleDrawer() {
      this.isOpen = !this.isOpen;
    }
  }
};
</script>

<style>
@import "https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css";

.drawer-wrapper {
  margin-top: 10px;
  display: flex;
  align-items: flex-start;
  gap: 5px;
}

.toggle-btn {
  margin-top: 5px;
  padding: 8px 12px;
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 18px;
  flex-shrink: 0;
  transition: background 0.2s;
}

.toggle-btn:hover {
  background: #e8e8e8;
}

.drawer {
  margin: 0;
  padding: 5px;
  width: fit-content;
  height: 100%;
  flex-shrink: 0;
  /* background-color: lightblue; */
}
</style>