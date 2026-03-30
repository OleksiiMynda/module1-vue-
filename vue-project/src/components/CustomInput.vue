<template>
  <div style="margin-bottom: 20px;">
    <label>Пошук: </label>
    <input
      type="text"
      :value="modelValue"
      @input="onInput"
      placeholder="Введіть запит..."
      style="padding: 5px;"
    />
  </div>
</template>

<script>
export default {
  props: {
    modelValue: String,
    modelModifiers: {
      default: () => ({})
    }
  },
  methods: {
    onInput(event) {
      let value = event.target.value;
      
      if (this.modelModifiers.uppercase) {
        value = value.toUpperCase();
      }
      
      this.$emit('update:modelValue', value);
    }
  }
};
</script>