<template>

<div class="container">

    <h1>Formulario Zapatos</h1>

    <form @submit.prevent="guardar">

        <div class="form-group">
            <label>Código</label>
            <input type="text" v-model="codigo" required>
        </div>

        <div class="form-group">
            <label>Nombre</label>
            <input type="text" v-model="nombre" required>
        </div>

        <div class="form-group">
            <label>Precio</label>
            <input type="number" v-model="precio" required>
        </div>

        <div class="form-group">
            <label>Marca</label>
            <input type="text" v-model="marca" required>
        </div>

        <button type="submit">Guardar</button>

        <button type="button" @click="consultar">
            Consultar
        </button>

        <button type="button" @click="actualizar">
            Actualizar
        </button>

        <button type="button" @click="limpiar">
            Limpiar
        </button>

    </form>

</div>

</template>

<script>

import axios from "axios";

export default {

    data() {

        return {

            codigo: "",
            nombre: "",
            precio: "",
            marca: ""

        }

    },

    methods: {

        guardar() {

            axios.post("http://localhost:8080/api/zapatos", {

                codigo: this.codigo,
                nombre: this.nombre,
                precio: this.precio,
                marca: this.marca

            })

            .then(() => {

            alert("Zapato guardado correctamente");

            this.$emit("actualizar-tabla");

            this.limpiar();

            })

            .catch((error) => {

                console.log(error);

                alert("Error al guardar");

            });

        },

        consultar() {

            axios.get("http://localhost:8080/api/zapatos/" + this.codigo)

            .then((response) => {

                this.codigo = response.data.codigo;
                this.nombre = response.data.nombre;
                this.marca = response.data.marca;
                this.precio = response.data.precio;

                alert("Registro encontrado");

            })

            .catch((error) => {

                console.log(error);

                alert("No existe ese registro");

            });

        },

        actualizar() {

            axios.put("http://localhost:8080/api/zapatos/actualizar/" + this.codigo, {

                codigo: this.codigo,
                nombre: this.nombre,
                marca: this.marca,
                precio: this.precio

            })

            .then(() => {

            alert("Registro actualizado");

            this.$emit("actualizar-tabla");

            this.limpiar();

            })

            .catch((error) => {

                console.log(error);

                alert("Error al actualizar");

            });

        },

        limpiar() {

            this.codigo = "";
            this.nombre = "";
            this.marca = "";
            this.precio = "";

        }

    }

}

</script>

<style scoped>

.container{

    padding:25px;
    border-radius:10px;
    box-shadow:0 2px 10px rgba(0,0,0,.1);

}

h1{

    text-align:center;

}

.form-group{

    margin-bottom:10px;

}

label{

    display:block;
    margin-bottom:5px;
    font-weight:bold;

}

input{

    width:20%;
    padding:10px;
    border:1px solid #ccc;
    border-radius:5px;
    box-sizing:border-box;

}

button{

    background:#2563eb;
    color:white;
    border:none;
    padding:15px;
    border-radius:15px;
    cursor:pointer;
    margin-right:15px;

}

button:hover{

    background:#1d4ed8;

}

</style>