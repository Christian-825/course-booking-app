<script>
	//In Composition API, there are two ways of creating "reactive states".
  	//We can use reactive() method to return a reactive state. The reactive() object is used better for objects.
  	//ref() also creates a reactive, trackable data within the component but is preferably used for primitive data types.

  	//import both ref and reactive methods from vue
  	//onMounted() can be used to run a function when the component is mounted.
	import { ref, reactive, onMounted, onBeforeMount, watch } from 'vue';
	import CourseComponent from '../components/CourseComponent.vue';
	import coursesData from '../data/coursesData.js';
	import api from '../api';
	import UserView from '../components/UserView.vue';
    import AdminView from '../components/AdminView.vue';

    import { useGlobalStore } from '../stores/global.js';

 	export default {
 		components: {
 			CourseComponent,
 			UserView,
            AdminView,
        	
 		},
	 	/* 
	      The setup() method was introduced in Vue 3 as part of the Composition API. It allows developers to create reusable logic in their components. It is called once, before the component is mounted and returns an object containing the data, methods and other reactive elements that the component needs. 
	    */
 		setup(){

 			const { user } = useGlobalStore();
 			const courses = reactive({data : []});

 			/*onBeforeMount(async () => {
 				let {data} = await api.get('/courses');

 				courses.data = data
 			})*/

 			watch([user], async () => {

                if(user.isLoading === false) {

                    if(user.isAdmin) {
                    let { data } = await api.get('/courses/all');

                        courses.data = data;
                    } else {
                        let { data } = await api.get('/courses');
                        console.log(data)
                        courses.data = data;

                    }
                }

            }, { immediate: true })

 			return {
 				courses,
 				user
 			}
 		}
 	}
</script>

<template>
	<div class="container">
		<p v-if="user.isLoading">Loading...</p>
        <AdminView v-if="user.isAdmin && !user.isLoading" :coursesData="courses.data" />
        <UserView v-if="!user.isAdmin && !user.isLoading" :coursesData="courses.data" />
	</div>
</template>