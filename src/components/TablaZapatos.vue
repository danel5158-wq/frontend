<template>

<div class="container">
    <h1>Tabla Zapatos</h1>

    <table>
        <thead>
            <tr>
                <th>Código</th>
                <th>Nombre</th>
                <th>Marca</th>
                <th>Precio</th>
                <th>Acciones</th>
            </tr>
        </thead>

        <tbody>

            <tr v-for="z in zapatos" :key="z.codigo">

                <td>{{ z.codigo }}</td>
                <td>{{ z.nombre }}</td>
                <td>{{ z.marca }}</td>
                <td>{{ z.precio }}</td>

                <td>
                    <button @click="editar(z)">
                Editar
                     </button>

                    <button @click="eliminar(z.codigo)">
                        Eliminar
                    </button>
                </td>

            </tr>

        </tbody>

    </table>

</div>

</template>

<script>

import axios from "axios";

export default {

    name: "TablaZapatos",

    data() {
        return {
            zapatos: []
        }
    },

   methods: {

    listarZapatos() {

        axios.get("http://localhost:8080/api/zapatos/Listar")

            .then((response) => {

                this.zapatos = response.data;

            })

            .catch((error) => {

                console.log(error);

            });

    },

    eliminar(codigo) {

        if (confirm("¿Desea eliminar este zapato?")) {

            axios.delete("http://localhost:8080/api/zapatos/" + codigo)

                .then(() => {

                    alert("Registro eliminado correctamente");

                    this.listarZapatos();

                })

                .catch((error) => {

                    console.log(error);

                    alert("Error al eliminar");

                });

        }

    },

    editar(z) {

        this.$emit("editar-zapato", z);

    }

},

    mounted() {

        this.listarZapatos();

    }

}

</script>

<style scoped>

.container{

    padding:25px;
    border-radius:10px;
    box-shadow:0 2px 10px rgba(0,0,0,.1);

}

table{

    width:100%;
    border-collapse:collapse;

}

th{

    background:#3498db;
    color:white;
    padding:12px;

}

td{

    padding:10px;
    text-align:center;
    border-bottom:1px solid #ddd;

}

tr:hover{

    background:#f5f5f5;

}

button{

    margin:5px;
    padding:8px 15px;
    border:none;
    border-radius:6px;
    cursor:pointer;
    background:#2563eb;
    color:white;

}

button:hover{

    background:#1d4ed8;

}

</style>