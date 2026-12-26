NOTAS DO PROJETO: SITE SORVETERIA MELK MILK (HTML/CSS/JS -> VUE.JS)
====================================================================

O QUE FOI FEITO
- Site da Sorveteria Melk Milk feito primeiro em HTML, CSS e JavaScript puro.
- Depois convertido para Vue 3 com Vite, dividido em componentes.
- Seções do site: menu, capa, categorias, cardápio, sobre e galeria, lojas,
  avaliações, "Monte seu pedido", rodapé e botão flutuante do WhatsApp.


O QUE APRENDI

1) CSS
- Variáveis (:root) para guardar cores e medidas em um lugar só.
- Cada item do menu tem uma cor própria usando variáveis dentro do
  :nth-child(), e a classe .active aplica a cor com degradê.
- Animação com @keyframes (efeito "pulinho" no item clicado) e
  prefers-reduced-motion para respeitar quem prefere sem animação.
- Se uma classe está escrita fixa no HTML (como "active" ou "selected"),
  o item já nasce marcado. A aparência depende da classe.

2) JavaScript puro
- classList.add / remove / toggle para trocar a aparência.
- addEventListener para reagir ao clique.
- Botões de + e - para a quantidade, com limite mínimo de 1.
- Montar a mensagem do pedido e abrir o WhatsApp com
  wa.me/NUMERO?text=... usando encodeURIComponent.
- Mostrar "Aberto agora" / "Fechado agora" comparando a hora atual com o
  horário de funcionamento (08:00 às 23:30).

3) VUE.JS
- Em Vue o site vira componentes (.vue), cada um com template (HTML),
  script e, se quiser, estilo.
- ref(): guarda um valor que, quando muda, atualiza a tela sozinho
  (ex.: a quantidade do pedido).
- :class="{ active: ativo === id }": o estado controla a aparência, sem
  precisar de classList.
- v-for: gera listas (produtos, lojas, avaliações) sem repetir HTML.
- v-model: liga o campo (select) ao valor no script.
- computed: valor calculado a partir de outros (sabores do produto
  escolhido, loja aberta ou fechada).
- watch: reage quando algo muda (limpar sabor ao trocar de produto).
- onMounted / onUnmounted: ligar e limpar o timer que atualiza o status
  das lojas a cada minuto.
- @click, @submit.prevent: eventos no template.
- O ícone do WhatsApp, que se repetia 5 vezes, virou um componente só.
- O número do WhatsApp ficou em um arquivo só (config.js), usado por todos
  os botões.

4) ESTRUTURA DO PROJETO
- public/imagens/  -> imagens do site (caminho /imagens/arquivo.jpg)
- src/assets/style.css -> CSS do site
- src/components/ -> um arquivo .vue por seção
- src/App.vue -> junta todos os componentes
- src/main.js -> inicia o Vue e importa o CSS
- index.html, package.json e vite.config.js na raiz

5) ERROS QUE APARECERAM E COMO RESOLVI
- "Could not read package.json": faltava o package.json na pasta. O npm
  procura esse arquivo para saber o que instalar. Resolvido criando o
  package.json e o vite.config.js.
- O terminal precisa estar dentro da pasta do projeto (a que tem o
  package.json). No Windows: cd "caminho\da\pasta" e conferir com dir.
- O aviso "allow-scripts" do esbuild durante o npm install pode ser
  ignorado; o projeto roda normalmente.

npm create vue@latest     # cria um projeto Vue novo, com tudo isso pronto
npm install               # baixa os pacotes (cria a node_modules)
npm run dev               # liga o site local em localhost:5173
npm run build             # gera a pasta dist/ com o site final
npm install nome-do-pacote  # adiciona um pacote novo ao projeto

Atualize sempre nos arquivos de trabalho, nunca dentro da dist/.

Para mudar	Edite aqui
CSS (cores, tamanhos, menu)	src/assets/style.css
Textos, sabores, avaliações, lojas	src/components/*.vue
Número do WhatsApp	src/config.js
Imagens	public/imagens/

COMANDOS PARA RODAR O PROJETO
(abrir o terminal DENTRO da pasta do projeto, a que tem o package.json)

ORDEM CERTA:

1º) npm install
    -> Baixa as peças que o projeto usa (Vue e Vite) para a pasta
       node_modules. Só precisa fazer UMA vez (ou quando trocar de PC /
       apagar a node_modules).

2º) npm run dev
    -> Liga o servidor local para ver o site no navegador, em
       http://localhost:5173/. Usar toda vez que for trabalhar no projeto.
       Para parar, apertar Ctrl + C no terminal.

Resumo: primeiro o npm install, depois o npm run dev.
Nos outros dias, só entrar na pasta e rodar npm run dev.

EXTRA (quando o site estiver pronto para publicar):
    npm run build
    -> Gera a pasta dist/ com o site pronto para colocar no ar.

COMO ABRIR O PROJETO MELK MILK DE NOVO

=====================================================================
=====================================================================
=====================================================================

PASSO 1: ABRIR O TERMINAL (CMD) DENTRO DA PASTA DO PROJETO

Pasta do projeto:
C:\Users\SAMUEL EDUARDO S\Desktop\ProjetosPessoais\melk-milk-vue

Jeito mais fácil:
- Abrir a pasta melk-milk-vue no Explorador de Arquivos
- Clicar na barra de endereço, apagar o texto, digitar cmd e apertar Enter

Outro jeito (abrir o CMD "do nada" e entrar na pasta):
cd "C:\Users\SAMUEL EDUARDO S\Desktop\ProjetosPessoais\melk-milk-vue"

Conferir se está no lugar certo:
dir
-> Tem que aparecer: package.json, src, public, index.html


PASSO 2: LIGAR O SERVIDOR

npm run dev
-> Liga o site no modo de trabalho. Abrir no navegador:
   http://localhost:5173/
-> Deixar o terminal aberto enquanto estiver usando o site.
-> Cada vez que salvar um arquivo, o navegador atualiza sozinho.
-> Para parar: apertar Ctrl + C no terminal (se pedir, digitar S e Enter).

(O npm install NÃO precisa rodar de novo. Já foi feito uma vez.
 Só rodar de novo se a pasta node_modules for apagada ou se mudar de PC.)


QUANDO O SITE ESTIVER PRONTO PARA PUBLICAR

1º) npm run build
    -> Gera/atualiza a pasta dist/ com a versão final do site.
       Rodar sempre de novo depois de mudar algo, antes de publicar.

2º) npm run preview
    -> Abre a versão final para testar em http://localhost:4173/
       (opcional, é só para conferir antes de publicar)
       Para parar: Ctrl + C.


ONDE EDITAR (nunca editar dentro da dist/)
- CSS ................ src/assets/style.css
- Textos e listas .... src/components/*.vue
- Número WhatsApp .... src/config.js
- Imagens ............ public/imagens/


RESUMO RÁPIDO
Abrir CMD na pasta  ->  npm run dev  ->  abrir http://localhost:5173/