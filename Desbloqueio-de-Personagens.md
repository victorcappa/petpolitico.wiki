Ao Passar de determinado level, desbloqueia uma nova batalha no canvas de Batalhas
Ao batalhar e ganhar, o personagem é desbloqueado no painel de seleção de personagens 
Na tela de "GANHOU" aparece "agora esse político está disponível no painel de seleção de personagens!"
Ele é liberado para compra.

* No Canvas EscolhaDebates, temos o painel com todos os personagens desbloqueáveis;
* Cada personagem possuí o script debates;
* Caso a variável levelIndice seja maior que levelDesblock, a imagem do personagem nesse painel é desbloqueada.
* cada personagem ativa o canvas de debatesEleições, para especificamente a batalha desse personagem (no sistema batalhas
* Na classe Sistema Batalhas, cada personagem desbloqueável tem um tipo de batalha para ele (ex.: DILMA)
* Ao vencer a batalha, o método VerificaBatalha() determina que, o playerPrefs que desbloqueia esse personagem, na classe DesbloqueioPersonagens, é 1 (verdadeira), desbloqueando o personagem.
* Ao desbloquear esse personagem, na classe SelecaoPersonagens, ele fica visível


