<template>
  <div class="home"></div>
  <h1>Homepage</h1>
  <p class="bg-blue text-white">Lorem ipsum dolor sit amet consectetur adipisicing elit. Dolorem sed dicta, totam fugit perspiciatis atque iure earum, inventore modi praesentium aperiam repellat impedit, hic consectetur obcaecati! Ut commodi accusamus magni.</p>
  <h1 class="text-h4">Normal Display</h1>
  <h1 class="text-h1">Massive Display</h1>
  <h1 class="text-caption">Caption Display</h1>
  <v-btn color="primary" class="ma-2">Primary Button</v-btn>
  <v-btn color="secondary" class="ma-2">Secondary Button</v-btn>
  <v-btn depressed class="bg-blue text--white ma-2">
    <v-icon left>mdi-email</v-icon>
    e-Mail me
  </v-btn>
  <br>
  <v-btn class="hidden-md-and-down">Click me (Breakpoint1)</v-btn>
  <br>
  <v-btn class="hidden-md-and-up">Click me (Breakpoint2)</v-btn>
  <br>
  <v-btn class="hidden-sm-only">Click me (Breakpoint Hide only on Small Screens)</v-btn>
</template>

<script>
export default {
}
</script>
