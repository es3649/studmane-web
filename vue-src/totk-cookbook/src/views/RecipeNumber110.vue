<script setup lang="ts">
import RecipeComponent from '@/components/RecipeComponent.vue';
</script>
<template>
  <RecipeComponent
    name="110: Cheesy Tomato"
    makes="about 8 servings (2 slices each)"
    :game_ingredients="['Wheat','Tomatoes','Cheese']"
  >
    <template #notes>
      Wheat, tomato, and cheese? This is literally just Bruschetta.
    </template>
    <template #ingredients>
      <ul>
        <li>1 loaf Italian bread, sliced</li>
        <li>2 Tbs + 2 tsp extra-virgin olive oil</li>
        <li>3 large, ripe tomatoes, diced</li>
        <li>8oz fresh Mozzarella, cut into 1/2-inch cubes</li>
        <li>1-2 Tbs Balsamic vinegar of Modena</li>
        <li>1-2 cloves garlic, minced</li>
        <li>2 Tbs fresh basil, chiffonade (cut into ribbons)</li>
        <li>Salt and pepper to taste</li>
      </ul>
    </template>
    <ol>
      <li>Preheat oven to 400˚F</li>
      <li>Using 2 Tbs olive oil, brush one side of each slice of bread with oil, and place on a baking sheet, oil side up. Toast for about 10 minutes, until edges begin to brown</li>
      <li>Meanwhile, mix tomatoes, Mozzarella, vinegar, 2 tsp oil, garlic, salt, and pepper in a large bowl, and toss to combine</li>
      <li>Just before serving, top each toasted slice with ~2 Tbs of the tomato and cheese mixture, and a few ribbons of basil</li>
    </ol>
  </RecipeComponent>
</template>