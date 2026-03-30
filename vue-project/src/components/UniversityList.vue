<template>
    <div>
        <UniversityItem
            v-for="uni in universities"
            :key="uni.id"
            :university="uni"
            @delete="$emit('delete-item', $event)"
        />
    </div>
</template>

<script>
import UniversityItem from './UniversityItem.vue';

export default {
  components: {
    UniversityItem
  },
  props: {
    universities: {
      type: Array,
      required: true
    }
  }
};
</script>

<style lang="scss" scoped>

</style>