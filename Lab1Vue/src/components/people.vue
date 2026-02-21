<template>
    <table class="table-zebra">
        <thead>
            <tr>
                <th>Name</th>
                <th>Age</th>
                <th>City</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="person in people">
                <td>{{person.name}}</td>
                <td v-if="person.age > 25">
                    <button class="btn btn-primary">
                    {{person.age}} </button> </td>
                <td v-else>
                    <button class="btn btn-secondary">
                        {{person.age}} </button>
                </td>
                <td v-bind:class="person.city === 'New York' ? 'bg-success' : ''">{{person.city}}</td>
            </tr>
        </tbody>
        </table>

        <br>
         <h2>Elderly People</h2>
         <table class="table-zebra">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Age</th>
                    <th>City</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="person in elderlyPeople">
                    <td>{{person.name}}</td>
                    <td>{{person.age}}</td>
                    <td>{{person.city}}</td>
                </tr>
            </tbody>
     

    </table>
    <br>
    <button class="btn btn-primary" @click="addPerson">
        Add Person
        </button>
</template>

<script setup>
import { ref, computed } from "vue";
const people = ref([
    { name: 'John Doe', age: 30, city: 'New York' },
    { name: 'Jane Smith', age: 25, city: 'Los Angeles' },
    { name: 'Emily Johnson', age: 35, city: 'Chicago' },
    { name: 'Michael Brown', age: 28, city: 'Houston' },
    { name: 'Sarah Davis', age: 12, city: 'Phoenix' },
    { name: 'David Wilson', age: 27, city: 'Philadelphia' },
    { name: 'Lisa Anderson', age: 19, city: 'San Antonio' },
    { name: 'James Martinez', age: 31, city: 'San Diego' }
]);

const addPerson = () => {
    people.value.push({ name: 'New Person', age: 61, city: 'Unknown' });
    console.log(people.value);
}   
const elderlyPeople = computed(() => {
    return people.value.filter(person => person.age > 25);
});
</script>