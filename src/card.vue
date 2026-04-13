<template>
  <div class="card box" draggable="true" @dragstart="onDragStart" @dragend="onDragEnd">
    <p class="card-header-title">
      {{ title }}
    </p>
    <div class="card-content">
      <div class="content">
        <div v-for="item in items" :key="item.id">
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
</style>