<template>
  <div class="card box" draggable="true" @dragstart="onDragStart" @dragend="onDragEnd">
    hello
    <Head></Head>
    <Dummy>
        <span>
            <div>
                <!-- <Slot /> -->
            </div>
        </span>
    </Dummy>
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