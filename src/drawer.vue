<template>
    <div class="drawer-wrapper">
      <button class="toggle-btn" @click="toggleDrawer" title="Toggle drawer">☰</button>
      <aside class="menu drawer" v-show="isOpen">
        <p class="menu-label">Cards</p>
        <ul class="menu-list">

        <li v-for="card in orderedCards" :key="card"><label>
          <input type="checkbox" :id="`${card}_check`"
            :checked="checkedCards[card]"
            @change="$emit('update:partChecked', card, $event.target.checked)"> 
            <span>{{ card }}</span>
        </label></li>
      </ul>
      </aside>
    </div>
</template>

<script>

export default {
  name: 'Drawer',
  data() {
    return {
      isOpen: false,
    };
  },
  props: {
    orderedCards: {
      type: Array,
      default: () => []
    },
    checkedCards: {
      type: Object,
      default: () => ({})
    }
  },
  emits: ['update:partChecked'],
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