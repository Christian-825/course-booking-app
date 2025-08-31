<template>
    <div class="container">
        <nav class="my-3" aria-label="breadcrumb">
            <ol class="breadcrumb">
                <li class="breadcrumb-item"><router-link to="/courses">Courses</router-link></li>
                <li class="breadcrumb-item active" aria-current="page">{{course.data ? course.data.name : '...'}}</li>
            </ol>
        </nav>
        <div class="row mx-auto my-3 gap-4 gap-md-0" v-if="course.data">
            <div class="col-12 col-md-6">
                <!-- placehold.co will generate a placeholder image based on the text provided -->
                <img 
                    class="img-fluid rounded"
                    :src="`https://placehold.co/600x400/63c3ff/ffffff?font=raleway&text=${encodeURIComponent(course.data.name)}`"
                >
            </div>
            <div class="col-12 col-md-6">
                <div class="d-flex gap-2 text-primary">
                    <h1 class="bi bi-mortarboard"></h1>
                    <h1 class="mb-3">{{course.data.name}}</h1>
                </div>
                <h6>Course Description:</h6>
                <p class="text-muted">
                    {{course.data.description}}
                </p>
                <p>
                    Price: PHP {{course.data.price}}
                </p>
                <!-- @click is a shorthand version of v-on:click -->  
                <button class="btn btn-primary" type="button" v-if="user.email && !user.isAdmin" @click="handleEnroll">Enroll</button>

                <button class="btn btn-primary" type="button" v-if="user.email &&user.isAdmin" disabled>Admin are not allowed to enroll</button>
                
                <router-link to="/login" class="btn btn-outline-danger" type="button" v-if="!user.email">Login to Enroll</router-link>
                
            </div>
        </div>

        <!-- Show a spinner if the course data is null or undefined -->
        <!-- This is why the initial value of course.data state is null. It will show the loading state when the data is not yet retrieved -->
        <div class="text-center my-5" v-if="!course.data">
            <div class="spinner-grow"></div>
        </div>

    </div>
</template>

<script setup>
    import { onBeforeMount, reactive} from 'vue';
    import { useRoute, useRouter } from 'vue-router';
    import api from '../api';
    import { useGlobalStore } from '../stores/global';
    import { Notyf } from 'notyf';

    const notyf = new Notyf();

    const { user } = useGlobalStore();

    const router = useRouter();

    const course = reactive({ data:null});

    async function handleEnroll(){

        let { data } = await api.post(`/enrollments/enroll`, {
            enrolledCourses: [
                {
                    courseId: course.data._id
                },
            ],
            totalPrice: course.data.price
        });

        if(data.success === true){
            notyf.success("Course Enrolled")
            router.push({path: '/courses'});
        } else {
            notyf.error("Enrollment Failed")
        }
    }

    onBeforeMount(async () => {
        const route = useRoute();

        let { data } = await api.get(`/courses/specific/${route.params.id}`);
        course.data = data;
    })
    
</script>