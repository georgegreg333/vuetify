<script setup>
  import { VList } from 'vuetify/lib/components';
  import { defineEmits } from 'vue';

  const emits = defineEmits(['selectOption'])

  const selectOption = (isColor) => {
    emits("selectOption", isColor)
  }
</script>

<template>
    <VNavigationDrawer 
    expand-on-hover
    rail
    >
        <v-list>
          <v-list-item
            prepend-avatar="https://randomuser.me/api/portraits/men/85.jpg"
            title="George Grigoriou"
            subtitle="georgegrigoriou333@gmailcom"
          ></v-list-item>
        </v-list>
        <VDivider />
          <v-list density="compact" nav>
            <v-list-item 
              prepend-icon="mdi-image" 
              title="Color Gallery" 
              value="color" 
              @click="selectOption(true)"
            />
            <v-list-item 
              prepend-icon="mdi-dialpad" 
              title="Grayspace Gallery" 
              value="color" 
              @click="selectOption(false)"
            />
          </v-list>
        
    </VNavigationDrawer>
</template>