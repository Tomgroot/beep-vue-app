<template>
  <div class="smile-rating d-flex" role="radiogroup">
    <button
      v-for="(smiley, value) in impressions"
      :key="value"
      type="button"
      role="radio"
      :aria-checked="String(object[property] === Number(value))"
      :class="[
        'smile-rating__option',
        object[property] === Number(value) &&
          `smile-rating__option--active ${colored ? smiley.color : 'accent'}`,
      ]"
      @click="updateObject(Number(value), property)"
    >
      <v-icon :color="object[property] === Number(value) ? 'white' : ''">
        {{ smiley.icon }}
      </v-icon>
      <span>{{ $t(smiley.label) }}</span>
    </button>
  </div>
</template>

<script>
import { impressions } from '@components/input-fields/impressions.js'

export default {
  props: {
    object: {
      type: Object,
      required: true,
    },
    property: {
      type: [String, Number],
      required: true,
    },
    // status colours (red/orange/green) are reserved for the overall impression
    colored: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return { impressions }
  },
  methods: {
    setInspectionEdited(bool) {
      this.$store.commit('inspections/setInspectionEdited', bool)
    },
    updateObject(value, property) {
      if (this.object[property] === value) {
        this.object[property] = null // allow to toggle if value has been set already
      } else {
        this.object[property] = value
      }
      this.setInspectionEdited(true)
    },
  },
}
</script>

<style lang="scss" scoped>
.smile-rating {
  gap: 8px;
}
.smile-rating__option {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 72px;
  padding: 8px;
  font-size: 14px;
  border: 1px solid $color-grey-light;
  border-radius: 6px;
  &--active {
    font-weight: 600;
    color: white;
    border-color: transparent;
  }
}
</style>
