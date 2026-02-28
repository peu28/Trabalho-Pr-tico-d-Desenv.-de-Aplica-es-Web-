# Trabalho-Pr-tico-d-Desenv.-de-Aplica-es-Web-
const swap = (vetor, pos1, pos2) => {
    [vetor[pos1], vetor[pos2]] = [vetor[pos2], vetor[pos1]];
};

const shuffle = (vetor, trocas) => {
    for (let i = 0; i < trocas; i++) {
        let p1 = Math.floor(Math.random() * vetor.length);
        let p2 = Math.floor(Math.random() * vetor.length);
        swap(vetor, p1, p2);
    }
};

const bubble_sort = (vetor) => {
    let n = vetor.length;
    for (let i = 0; i < n - 1; i++) {
        for (let j = 0; j < n - i - 1; j++) {
            if (vetor[j] > vetor[j + 1]) swap(vetor, j, j + 1);
        }
    }
};

const selection_sort = (vetor) => {
    let n = vetor.length;
    for (let i = 0; i < n - 1; i++) {
        let min_idx = i;
        for (let j = i + 1; j < n; j++) {
            if (vetor[j] < vetor[min_idx]) min_idx = j;
        }
        swap(vetor, i, min_idx);
    }
};

const quick_sort = (vetor, inicio, fim) => {
    if (inicio < fim) {
        let pivot_idx = particionamento(vetor, inicio, fim);
        quick_sort(vetor, inicio, pivot_idx - 1);
        quick_sort(vetor, pivot_idx + 1, fim);
    }
};

const particionamento = (vetor, inicio, fim) => {
    let pivot = vetor[fim];
    let i = inicio - 1;
    for (let j = inicio; j < fim; j++) {
        if (vetor[j] <= pivot) {
            i++;
            swap(vetor, i, j);
        }
    }
    swap(vetor, i + 1, fim);
    return i + 1;
};


function add() {
    const campoValor = document.getElementById('valor');
    const listaValores = document.getElementById('valores');
    const node = document.createElement('li');
    const texto = document.createTextNode(campoValor.value);
    node.appendChild(texto);
    listaValores.appendChild(node);
    campoValor.value = "";
}

function ordenar() {
    const listaValores = document.getElementById('valores');
    const listaSelecao = document.getElementById('algoritmo');
    let vetor = Array.from(listaValores.children).map(item => eval(item.innerHTML));
    
    const algoritmos = {
        0: () => bubble_sort(vetor),
        1: () => selection_sort(vetor),
        2: () => quick_sort(vetor, 0, vetor.length - 1)
    };
    
    algoritmos[listaSelecao.selectedIndex]();
    
    listaValores.innerHTML = vetor.map(val => `<li>${val}</li>`).reduce((total, item) => total + item, "");
}

function misturar() {
    const listaValores = document.getElementById('valores');
    let vetor = Array.from(listaValores.children).map(item => eval(item.innerHTML));
    shuffle(vetor, vetor.length * 2);
    listaValores.innerHTML = vetor.map(val => `<li>${val}</li>`).reduce((total, item) => total + item, "");
}


const receitas = [
    {
        titulo: "Arroz de Carreteiro",
        imagem: "arroz.png",
        preparo: "Refogue o charque, adicione o arroz e os temperos. Cozinhe até secar.",
        ingredientes: ["Arroz", "Charque", "Cebola", "Pimentão"]
    },
    {
        titulo: "Brigadeiro",
        imagem: "brigadeiro.png",
        preparo: "Misture tudo na panela e mexa até desgrudar do fundo.",
        ingredientes: ["Leite Condensado", "Cacau", "Manteiga"]
    }
];

const getListaIngredientes = (receita) => {
    const itens = receita.ingredientes.map(ing => `<li>${ing}</li>`).reduce((acc, item) => acc + item, "");
    return `<ul>${itens}</ul>`;
};

const getCard = (receita) => `
    <div class="card m-2" style="width: 250px;">
        <img src="${receita.imagem}" class="card-img-top" alt="${receita.titulo}">
        <div class="card-body">
            <h5 class="card-title">${receita.titulo}</h5>
            <div class="card-text">
                ${getListaIngredientes(receita)}
                <hr>
                ${receita.preparo}
            </div>
        </div>
    </div>
`;

function preencheCatalogo() {
    const pnl = document.getElementById('pnlCatalogo');
    pnl.innerHTML = receitas.map(getCard).reduce((acc, card) => acc + card, "");
}

<body class="container bg-warning">
    <h1>Usuários de Teste via REST</h1>
    <p><a href="https://reqres.in" target="_blank">Fonte: reqres.in</a></p>

    <div id="usuarios" class="container-fluid">
        <div class="row">
            <div v-for="(user, index) in users" :key="index" class="card col-md-3 p-2 m-3">
                <img :src="user.avatar" class="card-img-top">
                <div class="card-body">
                    <h5 class="card-title">{{user.first_name}} {{user.last_name}}</h5>
                    <p class="card-text">{{user.email}}</p>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/vue@2.6.14/dist/vue.js"></script>
    <script>
        var app = new Vue({
            el: '#usuarios',
            data() {
                return { users: [] }
            },
            mounted() {
                this.loadUsers();
            },
            methods: {
                loadUsers: function() {
                    fetch('https://reqres.in/api/users?per_page=10')
                        .then(response => response.json())
                        .then(json => { this.users = json.data; })
                        .catch(err => console.error("Erro ao carregar:", err));
                }
            }
        });
    </script>
</body>
