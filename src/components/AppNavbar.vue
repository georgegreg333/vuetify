<template>
  <div>
    <!-- NAVBAR -->
    <v-navigation-drawer
      v-model="drawer"
      app
      class="grey lighten-4"
    >
      <v-list>
        <v-list-item
          v-for="link in links"
          :key="link.title"
          router
          :to="link.route"
          @click="drawer = false"
        >
          <template v-slot:prepend>
            <v-icon class="text-black">{{ link.icon }}</v-icon>
          </template>
          <v-list-item-title class="text-black">
            {{ link.title }}
          </v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app flat>
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>Todo Tasks</v-toolbar-title>
      <v-spacer />
      <v-btn text>
        Sign Out
        <v-icon right>mdi-logout</v-icon>
      </v-btn>
    </v-app-bar>
  </div>
</template>

<script>
export default {
  name: "AppNavbar",
  data: () => ({
    drawer: false,
    links: [
      { title: "Dashboard", icon: "mdi-view-dashboard", route: "/" },
      { title: "My Projects", icon: "mdi-folder", route: "/projects" },
      { title: "Team", icon: "mdi-account", route: "/team" },
    ],
  }),
};
</script>