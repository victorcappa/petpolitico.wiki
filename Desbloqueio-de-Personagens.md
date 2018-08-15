Ao Passar de determinado level, desbloqueia uma nova batalha no canvas de Batalhas
Ao batalhar e ganhar, o personagem é desbloqueado no painel de seleção de personagens 
Na tela de "GANHOU" aparece "agora esse político está disponível no painel de seleção de personagens!"
Ele é liberado para compra.

**## CLASSES:**

1. Sistemas Batalha (criar o tipo da batalha para o personagem e colocar o playerPrefs de desblock, caso ganhe)
2. Partido Inimigo (criar o partido inimigo para a batalha desse personagem - somente com esse personagem)
3. DesbloqueioPersonagem

**## UNITY:**

1. No canvas DentroDoJogo, no painel da escolha de personagem, colocar o swapSprite, com o block para disabled e não deixar o botao como interactable;
2. No Canvas EscolhaDebates, temos o painel com todos os personagens desbloqueáveis (Cada personagem possuí o script debates; cada personagem ativa o canvas debateEleicoes para sua respectiva batalha)


