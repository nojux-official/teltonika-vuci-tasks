<template>
  <div class="card box" draggable="true" @dragstart="onDragStart" @dragend="onDragEnd">
    <p class="card-header-title">
      Card
    </p>
    <div class="card-content">
      <div class="content">
        <span v-for="item in items" :key="item.id">
          {{ item.render(item) }}
        </span>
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