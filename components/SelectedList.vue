<template>
  <div>
    <div v-if="items.length" class="list">
      <ItemCard
        v-for="item in items"
        :key="item.id"
        selected
        removable
        @click="$emit('remove', item)"
      >
        {{ item.name }}
      </ItemCard>
    </div>

    <div v-else class="empty">
      Ничего не выбрано
    </div>
  </div>
</template>

<script>
import ItemCard from "./ItemCard.vue"

export default {
  name: "SelectedList",

  components: { ItemCard },

  props: {
    items: {
      type: Array,
      required: true
    }
  }
}
</script>

<style scoped>
.list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.empty {
  color: #6fae8c;
}
</style>
