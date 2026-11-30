<script setup lang="ts">
import RecipeComponent from '@/components/RecipeComponent.vue';
</script>

<template>
  <RecipeComponent name="55: Cream of Mushroom Soup" 
    makes="4 servings"
    :game_ingredients="['Mushrooms','Hyrule Herb','Stambulb','Milk','Salt']">
    <template #ingredients>
      <ul>
        <li>4 Tbs Butter</li>
        <li>1 c Mushrooms, finely chopped</li>
        <li>1/4 c Flour</li>
        <li>3 c Milk</li>
        <li>1 tsp Salt</li>
        <li>1/2 tsp Pepper</li>
        <li>1/4 tsp Thyme</li>
      </ul>
    </template>
    <ol>
      <li>Melt butter in medium saucepan. Cook mushrooms in butter until slightly browned</li>
      <li>Whisk in flour, and continue to cook for a minute</li>
      <li>Add milk a little at a time, whisking until combined before adding more</li>
      <li>Mix in salt, pepper, and thyme</li>
      <li>Simmer until thickened</li>
    </ol>
  </RecipeComponent>
</template>