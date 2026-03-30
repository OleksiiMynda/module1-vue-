<template>
  <div style="font-family: Arial, sans-serif; max-width: 600px; margin: 0 auto;">
    <h1>Довідник студента: ВНЗ України</h1>

    <CustomInput v-model.uppercase="searchQuery" />

    <button @click="resetData" style="margin-bottom: 20px; padding: 5px 10px; cursor: pointer;">
      Відновити початковий список
    </button>

    <div v-if="filteredUniversities.length > 0">
      <UniversityList
        :universities="filteredUniversities"
        @delete-item="deleteUniversity"
      />
    </div>
    <div v-else>
      <p style="color: red;">Список порожній або за вашим запитом нічого не знайдено.</p>
    </div>
  </div>
</template>

<script>
import CustomInput from './components/CustomInput.vue';
import UniversityList from './components/UniversityList.vue';

export default {
  components: {
    CustomInput,
    UniversityList
  },
  data() {
    return {
      searchQuery: '',
      universities: []
    };
  },
  computed: {
    filteredUniversities() {
      const query = this.searchQuery.toLowerCase();
      if (!query) return this.universities;

      return this.universities.filter(uni => {
        return uni.name.toLowerCase().includes(query) ||
               uni.address.toLowerCase().includes(query) ||
               uni.accreditation.toLowerCase().includes(query) ||
               uni.faculties.toString().includes(query) ||
               uni.rating.toString().includes(query);
      });
    }
  },
  mounted() {
    const savedData = localStorage.getItem('universitiesData');
    const parsedData = savedData ? JSON.parse(savedData) : [];

    if (parsedData && parsedData.length > 0) {
      this.universities = parsedData;
    } else {
      this.resetData();
    }
  },
  watch: {
    universities: {
      handler(newValue) {
        localStorage.setItem('universitiesData', JSON.stringify(newValue));
      },
      deep: true
    }
  },
  methods: {
    deleteUniversity(id) {
      this.universities = this.universities.filter(uni => uni.id !== id);
    },
    resetData() {
      this.universities = [
        { id: 1, name: 'КНУ ім. Т. Шевченка', address: 'Київ, вул. Володимирська, 60', faculties: 13, accreditation: 'IV', rating: 1 },
        { id: 2, name: 'КПІ ім. І. Сікорського', address: 'Київ, пр. Перемоги, 37', faculties: 24, accreditation: 'IV', rating: 2 },
        { id: 3, name: 'ЛНУ ім. І. Франка', address: 'Львів, вул. Університетська, 1', faculties: 19, accreditation: 'IV', rating: 3 },
        { id: 4, name: 'УжНУ', address: 'Ужгород, пл. Народна, 3', faculties: 21, accreditation: 'IV', rating: 11 }
      ];
    }
  }
};
</script>
