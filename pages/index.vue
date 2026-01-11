<template>
  <div class="page">
    <div class="top">
      <div class="top-block">
        <h3>Выбранные вещи пользователя</h3>
        <SelectedList
          :items="selectedUserItems"
          @remove="removeUserItem"
        />
      </div>

      <div class="top-block">
        <h3>Выбранная вещь</h3>
        <ItemCard v-if="selectedShopItem" selected>
          {{ selectedShopItem.name }}
        </ItemCard>
        <div v-else class="empty">Ничего не выбрано</div>
      </div>
    </div>

    <div class="bottom">
      <div class="bottom-block">
        <h3>Вещи пользователя</h3>
        <div class="list">
          <ItemCard
            v-for="item in userItems"
            :key="item.id"
            :active="isUserItemSelected(item)"
            :disabled="isLimitReached && !isUserItemSelected(item)"
            @click="toggleUserItem(item)"
          >
            {{ item.name }}
          </ItemCard>
        </div>
      </div>

      <div class="bottom-block">
        <h3>Вещи на выбор</h3>
        <div class="list">
          <ItemCard
            v-for="item in shopItems"
            :key="item.id"
            :active="selectedShopItem?.id === item.id"
            @click="selectShopItem(item)"
          >
            {{ item.name }}
          </ItemCard>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import ItemCard from "@/components/ItemCard.vue"
import SelectedList from "@/components/SelectedList.vue"

export default {
  components: {
    ItemCard,
    SelectedList
  },

  data() {
    return {
      userItems: [
        { id: 1, name: "Shoes 1" },
        { id: 2, name: "Shoes 2" },
        { id: 3, name: "Shoes 3" },
        { id: 4, name: "Shoes 4" },
        { id: 5, name: "T-shirt 1" },
        { id: 6, name: "T-shirt 2" },
        { id: 7, name: "T-shirt 3" },
        { id: 8, name: "T-shirt 4" }
      ],
      shopItems: [
        { id: 11, name: "Jacket 1" },
        { id: 12, name: "Jacket 2" },
        { id: 13, name: "Jacket 3" },
        { id: 14, name: "Jacket 4" },
        { id: 15, name: "Hoodie 1" },
        { id: 16, name: "Hoodie 2" },
        { id: 17, name: "Hoodie 3" },
        { id: 18, name: "Hoodie 4" }
      ],
      selectedUserItems: [],
      selectedShopItem: null
    }
  },

  computed: {
    isLimitReached() {
      return this.selectedUserItems.length >= 6
    }
  },

  methods: {
    toggleUserItem(item) {
      const exists = this.selectedUserItems.some(i => i.id === item.id)
      if (exists) {
        this.removeUserItem(item)
      } else if (!this.isLimitReached) {
        this.selectedUserItems.push(item)
      }
    },

    removeUserItem(item) {
      this.selectedUserItems = this.selectedUserItems.filter(
        i => i.id !== item.id
      )
    },

    isUserItemSelected(item) {
      return this.selectedUserItems.some(i => i.id === item.id)
    },

    selectShopItem(item) {
      this.selectedShopItem = item
    }
  }
}
</script>

<style scoped>
.page {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #0b0f0c;
  color: #e6f5ea;
}

.top {
  height: 30%;
  display: flex;
  border-bottom: 2px solid #1f3d2b;
}

.bottom {
  height: 70%;
  display: flex;
}

.top-block,
.bottom-block {
  flex: 1;
  padding: 16px;
}

.list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.empty {
  color: #6fae8c;
}
</style>
