<template>
  <div id="App">
    <h1>Contatos</h1>
    <ul>
      <li v-for="contato in contatos" :key="contato.email">
        <Contact :contact="contato" />
        <button @click="removeContact(contato)">Remover</button>
      </li>
    </ul>
  </div>
</template>

<script>
import axios from 'axios';
import Contact from './Contact.vue';

export default {
  name: 'App',
  components: { Contact },
  data() {
    return {
      contatos: [],
      contact: { nome: '', email: '', foto: '' },
      contactOld: {}
    };
  },
  mounted() {
    this.getContacts();
  },
  methods: {
    async getContacts() {
      try {
        const response = await axios.get('http://127.0.0.1:5000/contacts');
        this.contatos = response.data.contacts; // ou response.data, depende do backend
      } catch (error) {
        console.error('Erro ao buscar contatos: ', error);
      }
    },

    async createContact() {
      try {
        const response = await axios.post('http://127.0.0.1:5000/contacts', {
          nome: this.contact.nome,
          email: this.contact.email,
          foto: this.contact.foto
        });
        this.contatos.push(response.data.contact);
        this.contact = { nome: '', email: '', foto: '' };
      } catch (error) {
        console.error('Erro ao adicionar contato:', error);
      }
    },

    async updateContact() {
      if (confirm(`Deseja atualizar os dados de ${this.contactOld.nome}?`)) {
        try {
          const response = await axios.put(
            `http://127.0.0.1:5000/contacts/${this.contactOld.email}`,
            {
              nome: this.contact.nome,
              email: this.contact.email,
              foto: this.contact.foto
            }
          );
          if (response.status === 200) {
            const index = this.contatos.findIndex(c => c.email === this.contactOld.email);
            if (index !== -1) {
              this.contatos.splice(index, 1, response.data.contact);
            }
          }
        } catch (error) {
          console.error('Erro ao atualizar contato:', error);
        }
      }
    },

    async updateContactName(contact, newName) {
      try {
        const response = await axios.patch(
          `http://127.0.0.1:5000/contacts/${contact.email}`,
          { nome: newName }
        );
        console.log(`Nome atualizado para: ${response.data.contact.nome}`);
      } catch (error) {
        console.error('Erro ao atualizar o nome do contato: ', error);
      }
    },

    async removeContact(contact) {
      if (confirm(`Apagar o contato: ${contact.email}?`)) {
        try {
          await axios.delete(`http://127.0.0.1:5000/contacts/${contact.email}`);
          this.contatos.splice(this.contatos.indexOf(contact), 1);
        } catch (error) {
          console.error('Erro ao remover o contato', error);
        }
      }
    },
  }
};
</script>

<style scoped>
#App {
  font-family: Avenir, Helvetica, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px;
  margin: 10px;
  border: 1px solid #ffffff;
  border-radius: 5px;
  transition: all 0.3s ease;
}

li:hover {
  background-color: #ffffe1;
  transform: scale(1.02);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  cursor: pointer;
}

button {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #d32f2f;
}

button:active {
  background-color: #f44336;
}

button:focus {
  outline: none;
}
</style>