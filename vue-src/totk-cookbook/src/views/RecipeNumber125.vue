<script setup lang="ts">
import RecipeComponent from '@/components/RecipeComponent.vue';
</script>

<template>
  <RecipeComponent
    name="125: Nut Cake"
    makes="8-10 servings"
    :game_ingredients="['Nuts','Wheat','Sugar','Butter']">
    <template #ingredients>
      <ul>
        <li>200g Flour</li>
        <li>18g Corn starch</li>
        <li>10g Baking powder</li>
        <li>1 tsp Ground ginger</li>
        <li>1/2 tsp Ground cinnamon</li>
        <li>1/4 tsp Ground nutmeg</li>
        <li>1/4 tsp Ground allspice</li>
        <li>1/4 tsp Ground cloves</li>
        <li>1/4 tsp Salt</li>
        <li>1/2c + 3/2 Tbs milk</li>
        <li>1 Egg</li>
        <li>1 tsp vanilla</li>
        <li>1/2c Butter, room temperature</li>
        <li>120g Dark brown sugar</li>
        <li>100g Raw pecans</li>
      </ul>
    </template>
    <ol>
      <li>Adjust oven rack to middle position and preheat to 350˚F</li>
      <li>Sift together flour, corn starch, baking powder, spices, and salt</li>
      <li>In a separate bowl, combine eggs, milk, and vanilla. Whisk to combine</li>
      <li>Using a hand mixer, mix butter into dry ingredients until flour is all incorporated, and the consistency is of gravel</li>
      <li>Add liquid ingredients into the dry while mixing continuously, about 1/3 of the liquid at a time</li>
      <li>Continue mixing while adding brown sugar</li>
      <li>Fold pecans into the mixture, and transfer to a greased loaf pan</li>
      <li>Bake for 45-60 minutes, until a toothpick inserted in the center comes out clean</li>
    </ol>
    <template #notes>
      Consider adding 2 eggs, and drop the extra milk. The above came out a little dry.
      <br/>
      Pay attention to baking time. somewhere between 45-1hr
      <br/>
      Add brown butter cream cheese frosting?
    </template>
  </RecipeComponent>
</template>
