<template>
  <div
    :class="['yes-no', { 'yes-no--small': small }]"
    role="radiogroup"
  >
    <button
      v-for="option in options"
      :key="option.value"
      type="button"
      role="radio"
      :aria-checked="String(isSelected(option.value))"
      :disabled="disabled"
      :class="[
        'yes-no__option',
        isSelected(option.value) && `yes-no__option--active ${option.color}`,
      ]"
      @click="updateObject(option.value, property)"
    >
      {{ $t(option.label) }}
    </button>
  </div>
</template>

<script>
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
    disabled: {
      type: Boolean,
      required: false,
      default: false,
    },
    small: {
      type: Boolean,
      required: false,
      default: false,
    },
    yesRed: {
      type: Boolean,
      required: false,
      default: false,
    },
  },
  computed: {
    options() {
      return [
        { value: 1, label: 'yes', color: this.yesRed ? 'red' : 'green' },
        { value: 0, label: 'no', color: this.yesRed ? 'green' : 'red' },
      ]
    },
  },
  methods: {
    isSelected(value) {
      return this.object[this.property] === value || this.object[this.property] === Boolean(value)
    },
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
.yes-no {
  display: inline-flex;
  overflow: hidden;
  border: 1px solid $color-grey-light;
  border-radius: 6px;
}
.yes-no__option {
  min-width: 64px;
  padding: 6px 16px;
  font-size: 14px;
  & + & {
    border-left: 1px solid $color-grey-light;
  }
  &--active {
    font-weight: 600;
    color: white;
  }
  &:disabled {
    opacity: 0.5;
  }
}
.yes-no--small .yes-no__option {
  min-width: 40px;
  padding: 2px 8px;
  font-size: 12px;
}
</style>
