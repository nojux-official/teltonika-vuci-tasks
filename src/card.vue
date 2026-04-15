<template>
  <div class="card" draggable="true" @dragstart="onDragStart" @dragend="onDragEnd">
    <div class="card-header">
      <p class="card-header-title is-5">{{ title }}</p>
      <div v-for="item in items" v-if="item.place && item.place === 'head'" :key="item.id" class="card-header-icon">
        <div v-if="item.type === 'bar'" class="is-flex is-flex-direction-column is-align-items-flex-end">
          <span class="is-size-7 has-text-link">{{ item.render(item) }}</span>
          <progress class="progress is-link is-small mt-1" :value="item.value" max="100" style="width: 100px;"></progress>
        </div>
      </div>
    </div>
    <div class="card-content">
      <div class="content">
        <div v-for="item in items" v-if="!item.place || (item.place && item.place !== 'head')" :key="item.id"
            :class="{ 'pb-3': true, 'item-row': !item.skip_break }">
          <div v-if="item.type === 'bar'">
            <div class="is-flex is-justify-content-space-between is-align-items-center mb-2">
              <span class="is-size-7 has-text-dark">{{ item.label }}</span>
              <span class="is-size-7 has-text-link">{{ item.render(item) }}</span>
            </div>
            <progress class="progress is-link is-small" :value="item.value" max="100"></progress>
          </div>
          <div v-else class="is-flex is-justify-content-space-between is-align-items-center">
            <span class="is-size-7 has-text-dark">{{ item.label }}</span>
            <span class="is-size-7 has-text-grey-light">{{ item.render(item) }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

export default {
  name: 'Card',
  data() {
    return {
      isDragging: false
    };
  },
  props: {
    title: {
      type: String,
      default: 'Card'
    },
    items: {
      type: Array,
      default: () => []
    }
  },
  computed: {
  },
  methods: {
    onDragStart(event) {
      this.isDragging = true;
      event.dataTransfer.effectAllowed = 'move';
    },
    onDragEnd(event) {
      this.isDragging = false;
    }
  }
};
</script>

<style>
.card {
  margin: 10px;
  width: 300px;
}
.card-content {
  background-color: var(--bulma-scheme-main);
}
.item-row:not(:last-child) {
  border-bottom: 1px solid #c5c5c5;
  margin-bottom: 1rem;
}
</style>