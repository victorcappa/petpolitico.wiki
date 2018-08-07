A passagem de cargo é feita quando:

1 - Personagem chega em determinado level
2 - Ganha a batalha de eleição desse level

Na classe Cargos, há a verificação, se o personagem passou de determinado level e se o personagem atingiu o cargo (o que é feito no sistema batalhas)

**Classe Cargos**

Há a verificação com playerprefs.getInt("nome do politico + cargo") --> "LulaVereador"
Para assumir o prefixo, esse playerprefss deve ser == 1

Isso é definido na classe SistemaBatalhas

**Classe SistemaBatalhas**

No método Insignias(), é definido o tipo de batalha (eleicao vereador, eleicao deputado...).
No state GANHOU, é colocado o playerPrefs.getInt("nome do politico + cargo") --> utilizado na classe Cargos
Para verificar quem deve ganhar o cargo é verificado outro playerPrefs ->
 PlayerPrefs.GetString("Candidato") == nome do politico
Esse playerPrefs é definido na classe  ConvocaEleicoes.

**Classe ConvocaEleicoes**

Nessa classe, é verificado quem está na scene na hora de ser convocado para as eleições, definindo que imagem aparece no jornal + qual nome do político que vai no PlayerPrefs.GetString("Candidato")