### 🧪 Calculadora Reativa com Vue.js

Este projeto foi desenvolvido como **exercício prático** para treinar os conceitos fundamentais de **reatividade no Vue 3**.

Diferente de uma calculadora tradicional baseada em cliques, aqui o objetivo é demonstrar como o Vue reage automaticamente às mudanças de estado, recalculando o resultado em tempo real conforme o usuário digita.

---

## 🚀 Tecnologias utilizadas

* Vue 3 (Composition API)
* Vite
* JavaScript
* HTML + CSS básico

---

## 🎯 Objetivo do Exercício

Praticar os conceitos centrais do Vue:

✔ `reactive()` → criação de estado reativo
✔ `v-model` → ligação bidirecional entre input e estado
✔ `computed()` → cálculo automático derivado do estado
✔ Atualização automática da interface (**sem eventos manuais**)

---

## ⚙️ Como funciona

O usuário informa:

* Um número no primeiro campo
* Escolhe a operação matemática no `<select>`
* Informa o segundo número

O Vue detecta qualquer alteração nesses valores e:

> recalcula o resultado automaticamente, sem precisar clicar em botão.

---

## 📂 Estrutura do Projeto

```
src/
 ├── App.vue
 └── main.js
```

Este projeto é propositalmente simples para focar apenas na mecânica da reatividade.

---

## 🧠 Exemplo de comportamento reativo

Ao digitar:

```
valor1 = 10
operacao = *
valor2 = 5
```

O resultado **aparece instantaneamente**:

```
Resultado: 50
```

Sem submit, sem botão, sem função chamada manualmente.

---

## 📦 Como rodar o projeto

Instale as dependências:

```bash
npm install
```

Execute o servidor de desenvolvimento:

```bash
npm run dev
```

Abra no navegador:

```
http://localhost:5173
```

---

## 📌 Finalidade

Este projeto não é voltado para UI ou portfólio visual.

Ele foi criado exclusivamente para:

* Fixar a lógica reativa do Vue
* Entender a diferença entre programação imperativa e declarativa
* Servir como base para aplicações mais complexas

---

## 👨‍💻 Autor

Desenvolvido por **Uillian De Freitas**
Estudante de Desenvolvimento **Full Stack JavaScript** pela EBAC.

```
