<template>
  <div class="card box" draggable="true" @dragstart="onDragStart" @dragend="onDragEnd">
    <p class="card-header-title">
      {{ title }}
      <div v-for="item in items" v-if="item.place && item.place === 'head'" :key="item.id">
        <div v-if="item.type === 'bar'">
          <label>{{ item.render(item) }}</label>
          <progress class="progress is-link is-small" :value="item.value" max="100"></progress>
        </div>
      </div>  
    </p>
    <div class="card-content">
      <div class="content">
        <div v-for="item in items" v-if="!item.place || (item.place && item.place !== 'head')" :key="item.id">
          <div v-if="item.type === 'bar'">
            <label>{{ item.render(item) }}</label>
            <progress class="progress is-link is-small" :value="item.value" max="100"></progress>
          </div>
          <span v-else>{{ item.render(item) }}</span>
          <br>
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
  height: 150px;
  overflow-y: auto;
  background-color: var(--bulma-scheme-main)
}
</style>