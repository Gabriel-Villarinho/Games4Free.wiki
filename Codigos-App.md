**Pagina Inicial:**

![Sem título](https://github.com/user-attachments/assets/3158e48a-9303-480c-9501-7f2d3366f2de)

<p>Essa classe é a pagina inicial que tem sua única função levar para a HomePage.</p>

**HomePage:**

<img width="630" height="566" alt="image" src="https://github.com/user-attachments/assets/31adc27b-5951-4890-a231-91d928c87a16" /> 

<img width="630" height="566" alt="image" src="https://github.com/user-attachments/assets/b1a44a61-3e61-4bf5-a6f6-6d79427b9c6b" />

<img width="699" height="485" alt="image" src="https://github.com/user-attachments/assets/0f48d1a3-d5a6-4231-99c2-58e762679a83" />

<img width="578" height="493" alt="image" src="https://github.com/user-attachments/assets/eb3a46a8-e86f-4044-9ba2-ce1b3f33dce6" />

<p>A Homepage utiliza o método pegarJogos para pegar os jogos listados e carregar com a página usando o initState, nessa tela foi utilizado o GridView.builder para mostrar todos os itens da lista jogos,  que quando interagido leva para outra página com o id do item escolhido.</p>


**Pagina do Jogo:**

<img width="500" height="640" alt="image" src="https://github.com/user-attachments/assets/45d785a7-9c06-4a57-9f34-4d41b5a4ae60" />

<img width="600" height="640" alt="image" src="https://github.com/user-attachments/assets/84b7e142-b2d4-4b43-aafa-5ed5eb590dcc" />

<img width="642" height="508" alt="image" src="https://github.com/user-attachments/assets/f305e1fd-81f7-469b-a4d0-70e67d128c62" />

<img width="583" height="550" alt="image" src="https://github.com/user-attachments/assets/8e6f2d8f-a00f-4ecb-9145-df224722f90b" />

<img width="884" height="429" alt="image" src="https://github.com/user-attachments/assets/23ac56ca-98d8-47c5-a5a6-f7d0abbc60ac" />

<p>A página JogoPage recebe um ID e a partir dele constrói a tela com os valores pertencentes a esse ID, o método carregarJogo faz a mesma coisa que o pegarJogos da pagina Home, porém utilizando o método getGame, nessa tela foi utilizado o ListView.builder para criar a lista de imagens e conteiners para adicionar a cor azul em determinados pontos.</p>

**Classe Service:**


![Sem título](https://github.com/user-attachments/assets/32abb404-730c-4ef1-942d-be62fa964f0d)

<p>A classe Service está conectando com a API utiliza a variável baseUrl para facilitar a codificação, O primeiro método getAllGames ele retorna todos os jogos grátis, a variável response pega os valores da API, o data pega o json da API e depois retorna uma lista apartir do json.
O metodo getGame ele filtra os jogos pelo ID fazendo da mesma forma  que o getAllGames.</p>


**Informação do Jogo:**

<img width="372" height="622" alt="image" src="https://github.com/user-attachments/assets/6a4b4e93-3fe4-4690-908d-3c4af7251a40" />

<img width="581" height="551" alt="image" src="https://github.com/user-attachments/assets/e64d7066-ccbd-47da-b221-c9e2cf1888f6" />

<img width="574" height="381" alt="image" src="https://github.com/user-attachments/assets/4add7da2-78b0-4ef9-b632-53808c813402" />

<p>A página JogoPage recebe um ID e a partir dele constrói a tela com os valores pertencentes a esse ID, o método carregarJogo faz a mesma coisa que o pegarJogos da pagina Home, porém utilizando o método getGame, nessa tela foi utilizado o ListView.builder para criar a lista de imagens e conteiners para adicionar a cor azul em determinados pontos.</p>
