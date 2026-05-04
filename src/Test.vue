<script setup lang="ts"></script>

<template>
  <div></div>
</template>

<style lang="scss" scoped>
// This works
@use "./file";
// This doesn't work, it tries to open 'file2.scss', the correct file to open would be '_file2.scss'
@use "./file2";
// This doesn't work, it tries to open file3.scss, the correct file to open would be 'file3/index.scss'
@use "./file3";
// This doesn't work, it tries to open file4.scss, the correct file to open would be 'file4/_index.scss'
@use "./file4";

// All of these work in a regular .scss file, check test.scss
</style>
