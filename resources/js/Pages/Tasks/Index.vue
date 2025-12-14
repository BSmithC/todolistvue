<template>
    <Head title="Tasks" />
    <AuthenticatedLayout>
        <template #header>
            <h2 class="text-xl font-semibold leading-tight text-gray-800">
                Tasks
            </h2>
        </template>
        <Link :href="route('tasks.create')">NO LO HAGAS GOKUUSS</Link>
        <table class="table-fixed">
            <thead>
                <tr>
                    <th>Title</th>
                    <th>Description</th>
                    <th>Status</th>
                    <th>Action</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="task in tasks" :key="task.id">
                    <td>{{ task.title }}</td>
                    <td>{{ task.description }}</td>
                    <td>{{ task.status ? 'active' : 'inative' }}</td>
                    <td><Link :href="route('tasks.edit', task.id)">Edit</Link></td>
                    <td><button @click="deleteTask(task.id)" as="button">Delete</button></td>
                </tr>
            </tbody>
        </table>
    </AuthenticatedLayout>
</template>

<script>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';

export default {
    props: {
        tasks: Object,
    },
    components:{
        AuthenticatedLayout,
        Head,
        Link,
    },
    methods:{
        deleteTask(id){
            this.$inertia.delete(route('tasks.destroy',id));
        }
    }

}
</script>
