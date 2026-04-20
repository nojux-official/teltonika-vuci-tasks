<template>
  <div class="card">
    <div class="card-header">
      <p class="card-header-title is-5">{{ title }}</p>
      <div v-for="item in items" v-if="item.place && item.place === 'head'" :key="item.id" class="card-header-icon">
        <div v-if="item.type === 'bar' || item.type === 'bars'" class="is-flex is-flex-direction-column is-align-items-flex-end">
          <span class="is-size-7 has-text-link">{{ item.render(item) }}</span>
          <div v-if="item.bars === undefined">
            <progress v-if="item.value !== undefined" class="progress is-link is-small mt-1" :value="item.value" max="100" style="width: 100px;"></progress>
            <progress v-else class="progress is-link is-small mt-1" style="width: 100px;"></progress>
          </div>
          <div v-else class="multiple-bars-head">
            <div v-for="(bar, index) in item.bars" :key="index">
              <progress class="progress is-link is-small mt-1" :value="bar.value" max="100" style="width: 100px;"></progress>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="card-content">
      <div class="content">
        <div v-for="item in bodyItems" :key="item.id"
            :class="{ 'pb-3': true, 'item-row': !item.skip_break }">
          <div v-if="item.type === 'bar' || item.type === 'bars'">
            <div class="is-flex is-justify-content-space-between is-align-items-center mb-2">
              <span class="is-size-7 has-text-dark">{{ item.label }}</span>
              <span class="is-size-7 has-text-link">{{ item.render(item) }}</span>
            </div>
            <div v-if="item.bars === undefined">
              <progress v-if="item.value !== undefined" class="progress is-link is-small" :value="item.value" max="100"></progress>
              <progress v-else class="progress is-link is-small" :value="item.value" :class="colors[Math.floor(Math.random() * colors.length)]"></progress>
            </div>
            <div v-else class="multiple-bars">
              <div v-for="(bar, index) in item.bars" :key="index" class="mb-1">
                <div class="is-flex is-justify-content-flex-end" style="font-size: 0.75rem;">
                  <span class="has-text-link">{{bar.label}}: {{ bar.value }}%</span>
                </div>
                <progress class="progress is-link is-small" :value="bar.value" max="100"></progress>
              </div>
            </div>
          </div>
          <div v-else class="is-flex is-justify-content-space-between is-align-items-center">
            <span class="is-size-7 has-text-dark">{{ item.label }}</span>
            <span class="is-size-7 has-text-grey-light">{{ item.render(item) }}</span>
          </div>
        </div>
        <div v-if="items.length === 0 " class="has-text-centered has-text-grey-light py-5">
          <span class="" :class="text_colors[Math.floor(Math.random() * text_colors.length)]">Loading...</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

export default {
  name: 'Card',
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
  emits: ['message'],
  data(){
    return {
      colors:[
        'is-primary', 'is-link', 'is-info', 'is-success', 'is-warning', 'is-danger'
      ],
      text_colors:[
        'has-text-primary', 'has-text-link', 'has-text-info', 'has-text-success', 'has-text-warning', 'has-text-danger'
      ]
    }
  },
  computed: {
    bodyItems() {
      return this.items.filter(item => {
        return !item.place || item.place !== 'head';
      }).slice(0, 4);
    }
  },
  watch: {
    items(newItems) {
      const bodyItems = this.items.filter(item => {
        return !item.place || item.place !== 'head';
      });
      if(bodyItems.length > 4){
        this.$emit('message', `${this.title}: Card component is designed to display a maximum of 4 items. Extra items will be ignored.`);
      } 
    }
  },
  methods: {
    getRandomColor() {
      return colors[Math.floor(Math.random() * colors.length)];
    }
  }
};
</script>

<style>
.card {
  margin: 10px;
  margin-bottom: inherit;
  width: 300px;
  cursor: move;
  user-select: none;
}
.card-content {
  background-color: var(--bulma-scheme-main);
}
.item-row:not(:last-child) {
  border-bottom: 1px solid #c5c5c5;
  margin-bottom: 1rem;
}

.multiple-bars {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.multiple-bars-head {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
</style>