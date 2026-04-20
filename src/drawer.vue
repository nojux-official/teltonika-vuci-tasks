<template>
    <div class="drawer-wrapper">
      <button class="toggle-btn" @click="toggleDrawer" title="Toggle drawer">☰</button>
      <aside class="menu drawer box" v-show="isOpen">
        <p class="menu-label">Cards</p>
        <ul class="menu-list">
          <li v-for="cardName in cardOrder" :key="cardName">
            <label>
              <input type="checkbox" :id="`${cardName}_check`" :checked="getCheckedState(cardName)" @change="$emit(`update:${cardName}Checked`, $event.target.checked)">
                <span>{{ formatCardName(cardName) }}</span>
            </label>
          </li>
      </ul>
      </aside>
    </div>
</template>

<script>

export default {
  name: 'Drawer',
  props: {
    checkedCards: {
      type: Object,
      required: true
    },
    cardOrder: {
      type: Array,
      required: true
    },
  },
  data() {
    return {
      isOpen: false,
    };
  },
  watch: {
  },
  emits: ['update:systemChecked', 'update:lanChecked', 'update:wanChecked', 'update:recentNetworkEventsChecked', 'update:recentSystemEventsChecked'],
  computed: {
  },
  methods: {
    toggleDrawer() {
      this.isOpen = !this.isOpen;
    },
    getCheckedState(cardName) {

      const key = `${cardName}Checked`;
      return this.checkedCards[key] !== undefined ? this.checkedCards[key] : false;
    },
    formatCardName(cardName) {
      return cardName.charAt(0).toUpperCase() + cardName.slice(1);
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