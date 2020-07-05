Base contexte wiki extremis : 
https://github.com/gabriellevy/TLMContreTLMCoutume/wiki/Templiers

### Féodalisme et titres de noblesse

#### nouvelle carac des templiers : C_TITRE_NOBLESSE avec valeurs : 
 * DUC
 * COMTE
 * BARON

#### fonction de répartition proportionnelle des titres (avec paramètre nobleObligatoire booléen au cas où on veut forcément un noble): 
à la naissance : 
 * 0.002 de chance d'être duc
 * 0.01 de chance d'être comte
 * 0.07 de chance d'être baron
=> donc les pères transhumanistes tirent sur cette table pour avoir éventuellement un titre de noblesse à léguer

#### génération automatique d'un suzerain de grade supérieur et forcément templier => quand on rejoint la coterie
PRE_SUZERAIN_

#### événement adoption (si non titré, si templier, si non prêtre)
musique "crusaders"
* proba +0.001 si métier >= 4
* proba +0.001 si métier >= 8
* proba -0.01 si criminel
* proba -0.01 si non chrétien
Le titre est hérité à la mort du père. (musique "a king is dead")
* changement de classe sociale ?

#### gain de vassaux à l'héritage ?
* proba +0.01 si combat >= 4

#### Mariage arrangé (si pas marié, si père vivant et a titre, si age > 13 ans)
proba 0.005
avec une templière
* musique "a royal marriage"