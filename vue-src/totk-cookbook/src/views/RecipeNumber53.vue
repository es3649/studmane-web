<script setup lang="ts">
import RecipeComponent from '@/components/RecipeComponent.vue';
</script>

<template>
  <RecipeComponent name="53: Cream of Vegetable Soup" 
    makes="4 servings"
    :game_ingredients="['Hyrule Herb','Stambulb','Milk','Salt']">
    <template #ingredients>
      <ul>
        <li>4 Tbs Butter</li>
        <li>1/4 c Celery, finely chopped</li>
        <li>1/4 c Carrot, finely chopped</li>
        <li>1 clove Garlic, minced</li>
        <li>1/4 c Flour</li>
        <li>3 c Milk</li>
        <li>1 tsp Salt</li>
        <li>1/2 tsp Pepper</li>
        <li>1/2 tsp Celery seed</li>
      </ul>
    </template>
    <ol>
      <li>Melt butter in medium saucepan. Cook celery and carrots in butter until softened</li>
      <li>Add garlic and continue to cook for about 30s</li>
      <li>Whisk in flour, and continue to cook for a minute</li>
      <li>Add milk a little at a time, whisking until combined before adding more</li>
      <li>Mix in salt, pepper, and celery seed</li>
      <li>Simmer until thickened</li>
    </ol>
  </RecipeComponent>
</template>