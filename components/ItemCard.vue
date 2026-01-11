<template>
  <div
    class="item"
    :class="{
      active,
      disabled,
      selected
    }"
    @click="handleClick"
  >
    <slot />
    <span v-if="removable" class="remove">×</span>
  </div>
</template>

<script>
export default {
  name: "ItemCard",

  props: {
    active: Boolean,
    selected: Boolean,
    disabled: Boolean,
    removable: Boolean
  },

  methods: {
    handleClick() {
      if (this.disabled) return
      this.$emit("click")
    }
  }
}
</script>

<style scoped>
.item {
  padding: 8px 14px;
  border: 1px solid #2e7d5a;
  background: #0f1a14;
  cursor: pointer;
  transition: 0.2s;
}

.item:hover {
  background: #183d2a;
}

.item.active {
  background: #1e6f4b;
  border-color: #4caf50;
}

.item.selected {
  background: #2e8b57;
  border-color: #7dffb3;
}

.item.disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.remove {
  margin-left: 8px;
  font-weight: bold;
  color: #0b0f0c;
}
</style>
