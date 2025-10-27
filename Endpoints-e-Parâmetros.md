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

Os dados retornados pela API incluem<br>
id (int) – identificador do jogo;<br>
title (String) – nome do jogo;<br>
thumbnail (String) – URL da imagem;<br>
genre (String) – gênero do jogo;<br>
platform (String) – plataforma do jogo;<br>
short_description (String) – breve descrição;<br>
publisher (String) – distribuidora;<br>
developer (String) – desenvolvedora;<br>
release_date (String) – data de lançamento;<br>
freetogame_profile_url (String) – link do perfil no FreeToGame.