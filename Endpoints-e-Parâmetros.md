# Endpoints

Os endpoints disponíveis são:

•	/games, que lista todos os jogos;<br>
•	/game?id={id}, que retorna detalhes de um jogo específico;<br>
•	/games?platform={plataforma}, que filtra por plataforma;<br>
•	/games?category={categoria}, que filtra por categoria;<br>
•	/games?sort-by={ordem}, que ordena os resultados;<br>

Na aplicação, serão implementados os seguintes métodos: /games, /games?platform={plataforma} e /games?category={categoria}.

# Parâmetros

Os principais parâmetros utilizados são: “platform” para filtrar por plataforma, “category” para categoria, “sort-by” para definir a ordem e “id” para identificar o jogo.

# Dados retornados

Os dados retornados pela API incluem o identificador do jogo (id), título (title), imagem (thumbnail), gênero (genre), plataforma (platform), breve descrição (short_description), link para obter o jogo (game_url), publicadora (publisher), desenvolvedora (developer), data de lançamento (release_date) e o link do perfil no FreeToGame (freetogame_profile_url).