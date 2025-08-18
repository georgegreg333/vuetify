<template>
  <v-container class="pa-4">
    <h1 class="text-h4 font-weight-bold mb-6">Projects View</h1>
    <p>Here you can see an overview of your projects.</p>
  </v-container>
  <v-container>
    <v-row>
      <v-col cols="12">
        <v-card>
          <v-card-title>My Projects</v-card-title>
          <v-card-text>
            <v-list>
              <v-list-item v-for="project in projects" :key="project.title" class="project" :class="project.status">
                <v-list-item-content>
                  <v-list-item-title>{{ project.title }}</v-list-item-title>
                  <v-list-item-subtitle>{{ project.person }} - Due: {{ project.due }}</v-list-item-subtitle>
                  {{ project.content }}
                </v-list-item-content>
                <v-list-item-action>
                  <v-icon-btn icon="mdi-delete-outline" size="24" @click="deleteProject(project)"></v-icon-btn>
                </v-list-item-action>
              </v-list-item>
            </v-list>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import { VIconBtn } from 'vuetify/labs/VIconBtn'
export default {
  name: "ProjectsView",
  data() {
    return {
      projects: [
        { title: 'Design a new website', person: 'The Net Master', due: '1st Jan 2019', status: 'ongoing', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
        { title: 'Code up the homepage', person: 'Chun Li', due: '10th Jan 2019', status: 'complete', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
        { title: 'Design video thumbnails', person: 'Ryu', due: '20th Dec 2018', status: 'complete', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
        { title: 'Create a community forum', person: 'Gouken', due: '20th Oct 2018', status: 'overdue', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
      ],
      dialog: false,
      selectedItem: null,
    };
  },
  methods: {
    deleteProject(item) {
      this.projects = this.projects.filter(project => project !== item)
    }
  },
  components: {
    VIconBtn
  }
};
</script>

<style>
.project.complete, .task.complete {
  border-left: 4px solid #3CD1C2;
}
.project.ongoing, .task.ongoing {
  border-left: 4px solid orange;
}
.project.overdue, .task.overdue {
  border-left: 4px solid tomato;
}
</style>