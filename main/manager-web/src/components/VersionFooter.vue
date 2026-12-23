<template>
  <div class="copyright" style="display: none;"></div>
</template>

<script>
export default {
  name: 'VersionFooter',
  mounted() {
    this.$store.dispatch('fetchPubConfig');
  }
};
</script>
