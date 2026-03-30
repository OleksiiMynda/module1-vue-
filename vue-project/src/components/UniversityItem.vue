<template>
    <div>
        <h3>{{ university.name }}</h3>
        <ul>
            <li>Адреса: {{ university.address }}</li>
            <li>Кількість факультетів: {{ university.faculties }}</li>
            <li>Рівень акредитації: {{ university.accreditation }}</li>
            <li>Рейтинг: {{ university.rating }}</li>
        </ul>
    
        <button @click="$emit('delete', university.id)">
        Вилучити
        </button>
        <hr />
    </div>
</template>

<script>
export default {
  props: {
    university: {
      type: Object,
      required: true
    }
  }
};
</script>

<style lang="scss" scoped>

</style>