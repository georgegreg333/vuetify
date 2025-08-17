<template>
  <v-container class="pa-4">
    <h1 class="text-h4 font-weight-bold mb-6">Dashboard</h1>
    <p>Welcome to your dashboard. Here you can see an overview of your tasks and projects.</p>
  </v-container>
  <v-container>
    <v-row>
      <v-col cols="12" md="6">
        <v-card>
          <v-card-title>Upcoming Tasks</v-card-title>
          <v-card-text>
            <v-list>
              <v-list-item v-for="task in tasks" :key="task.title" class="task" :class="task.status">
                <v-list-item-content>
                  <v-list-item-title>{{ task.title }}</v-list-item-title>
                  <v-list-item-subtitle>{{ task.person }} - Due: {{ task.due }}</v-list-item-subtitle>
                </v-list-item-content>
                <v-list-item-action>
                  <v-btn text @click="openDialog(task)">View</v-btn>
                </v-list-item-action>
              </v-list-item>
            </v-list>
          </v-card-text>
        </v-card>
      </v-col>
      <v-col cols="12" md="6">
        <v-card>
          <v-card-title>Recent Projects</v-card-title>
          <v-card-text>
            <v-list>
              <v-list-item v-for="project in projects" :key="project.title" class="project" :class="project.status">
                <v-list-item-content>
                  <v-list-item-title>{{ project.title }}</v-list-item-title>
                  <v-list-item-subtitle>{{ project.person }} - Due: {{ project.due }}</v-list-item-subtitle>
                </v-list-item-content>
                <v-list-item-action>
                  <v-btn text @click="openDialog(project)">View</v-btn>
                </v-list-item-action>
              </v-list-item>
            </v-list>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </v-container>

  <v-dialog v-model="dialog" max-width="600px">
    <v-card>
      <v-card-title>
        {{ selectedItem?.title }}
        <v-spacer></v-spacer>
        <v-btn icon @click="dialog = false">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card-title>
      <v-card-subtitle>
        {{ selectedItem?.person }} - Due: {{ selectedItem?.due }}
      </v-card-subtitle>
      <v-card-text>
        {{ selectedItem?.content }}
      </v-card-text>
    </v-card>
  </v-dialog>

</template>

<script>
export default {
  name: "DashboardView",
  data() {
    return {
      tasks: [
        { title: 'Hire a software engineer', person: 'Chif of staff', due: '31st Jan 2022', status: 'complete', content: 'Need to hire!'},
        { title: 'Go shopping', person: 'Chun Li', due: '10th Jan 2019', status: 'ongoing', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
        { title: 'Pay bills', person: 'Ryu', due: '20th Dec 2018', status: 'complete', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
        { title: 'Go to dentist', person: 'Gouken', due: '20th Oct 2018', status: 'overdue', content: 'Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt consequuntur eos eligendi illum minima adipisci deleniti, dicta mollitia enim explicabo fugiat quidem ducimus praesentium voluptates porro molestias non sequi animi!'},
      ],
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
    openDialog(item) {
      this.selectedItem = item;
      this.dialog = true;
    }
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