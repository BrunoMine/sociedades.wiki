# Erros conhecidos

- Vilas aparecem de maneira descontrolada

# Objetivos do projeto:

- v0.9-beta
- [X] Trocar montagem de estruturas de minetest.set_node para minetest.place_schematic conforme [citado no fórum](https://forum.minetest.net/viewtopic.php?f=9&t=15382#p230675)
- [X] Salvar dados das vilas em tabelas permanetes com o nome "vila_<numero>" onde terá os arquivos de estruturas da vila e outros dados entre eles as estruturas que serão organizadas por numero (ex. "estrutura_<numero>"). Usar o memor para gerenciar esses dados.
- [X] Criar bau de casa dos sunos para as casas da vila e associar o bau criado com o numero da estrutura correspondente.
- [X] Criar uma história mais detalhada para os sunos definindo características das estruturas da vila deles (os detalhes da historia devem ficar aqui na wiki do projeto)
- [X] Criar estruturas melhoradas para os sunos
- [X] Criar um sistema de documentação de estruturas (criador, licença, caracteristicas de nodes que tem para melhor controle de versões)
- [X] Arrumar documentação sobre os sunos aqui na wiki e deixar o README dele com uma breve descrição deixando o link para mais detalhamento na wiki

- v1.0
- [X] Ajustar parâmetros de surgimento de vilas
- [X] Criar mob aleatório da vila dos sunos (mortal comum)
- [X] Criar node de fundamento para as estruturas
- [X] Criar sistema de montagem de estrutura atraves dos fundamentos
- [X] Criar edifício Casa Comunal para ser criado de alguma forma pelo jogador 
- [X] Possibilitar jogador criar uma Casa Comunal através de um fundamento ganho com os sunos (o jogador que cria a Casa Comunal já define um nome para a vila no mesmo instante)
- [ ] Adicionar controle de pontos de popularidade da vila através da prefeitura [CANCELADO]
- [X] Permitir jogador conseguir fundamentos de estruturas para a vila através da Casa Comunal (com um menu de estruturas que dependem de vários fatores para serem usadas entre eles: população da vila e itens do jogador)
- [X] Vilas com população 0 ficam abandonadas e todos os fundamentos são removidos
- [X] Adicionar estruturas de lojas
- [ ] Permitir internacionalização com Intllib 
- v1.1