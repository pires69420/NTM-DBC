
# NTM DBC

1. [Instalação](#instalação)
2. [Como Começar](#como-começar)
3. [Atributos](#atributos)
4. [Classes](#classes)
5. [Raças](#raças)
6. [Skills](#skills)
7. [Técnicas de Ki](#técnicas-de-ki)
8. [Maestria de transformações](#maestria-de-transformações)
9. [Trades](#trades)
10. [Outras Versões](#outras-versões)

---

Modpack com NTM: Space e Dragon Block C como mods principais, contendo OpenComputers, Applied Energistics 2, Buildcraft, Bibliocraft, CustomNPC+ DBC Addon e outros como suporte. Não julgue meus gostos.

Este modpack não abrange conteúdo de Dragon Ball Super e tampouco de Dragon Ball GT.

## Instalação

Acesse [este link]() (mediafire porquê o GitHub é uma bixinha que não aceita arquivos moderadamente grandes) para baixar a versão mais recente, então abra o [Prism Launcher](https://prismlauncher.org/download/), vá em "Add Instance" e importe-a. Alternativamente poderá extrair o zip e adicionar as pastas manualmente à uma nova instância forge 1.7.10.

## Como Começar

Leia com calma este documento para saber o que cada raça e classe faz, então pressione V (tecla padrão) para iniciar a criação de personagem. Ao fim dela, tenha certeza de selecionar "Ki" como seu Power Type.

Para ficar mais forte, é necessário farmar TP (training points), que é ganho lutando e treinando. Eu tomei o cuidado de enfraquecer o player de tal modo que mobs vanilla apresentam perigo real no início, então se equipe e use os treinos de concentração e air boxing diários. Tenha paciência, pois o progresso de poder é lento.

Perceberá que começou o jogo com 3 lingotes de cobalto, dois gravetos, uma semente dos deuses e um peso de peso 5. Use o cobalto para fazer uma picareta ou machado. Este material é um de muitos que possui habilidades especiais configuráveis com a tecla Alt (tecla padrão). Não me agrada quando ferramentas quebram, então adicionei um mod que dá a todos os itens a tag de inquebrável. Para equipar o peso e roupas, segura Ctrl (tecla padrão) e abra o inventário.

Ao morrer, será transportado ao Outro Mundo™, onde sofrerá uma penalidade de 5 minutos antes que possa reviver e ser transportado de volta ao spawn do mundo. Também há a possibilidade de viajar o Caminho da Serpente™ para chegar ao planeta do kaioh do norte, cuja função é treinar e aprender skills diferentes das de Kami-sama.

NEI (Not Enough Items) é o seu melhor amigo, juntamente da [wiki](https://nucleartech.wiki/wiki/Main_Page), use-os para saber o que fazer no NTM. Geralmente se começa com uma stirling engine ou solar boiler como geração, e crucible, blast furnace, burner press e shredder como máquinas. Então se segue o refinamento de petróleo.

## Atributos

A quantia máxima de atributos é 1000.

- STR: Strength
- DEX: Dexterity
- CON: Constitution
- WIL: Will Power
- MND: Mind, de fato o atributo mais importante; possibilita aumentar o ganho de TP (training points) e serve como moeda para ganho e melhora de skills
- SPI: Spirit

### Stats

- Melee Damage (STR): dano de ataques corpo-a-corpo
- Defense (DEX + Endurance): redução de dano
- Body (CON): quantidade máxima de vida
- Action Time (DEX e CON): endlag de ataques (?)
- Ki Power (WIL): dano de ataques de ki
- Max Ki (SPI): quantidade máxima de ki
- Running (DEX + Dash skill): velocidade de corrida
- Flying (MND + Fly skill): velocidade de voo

#### Stats Escondidos

Atributos invisíveis na ficha do personagem mas presentes na programação do mod.

- Stamina (?): quantidade máxima de stamina
- Max Skills (?): quantidade máxima de skills
- Speed (?): possivelmente velocidade de correr
- Regen Rate Body (?): taxa de regeneração de vida
- Regen Rate Stamina (?): taxa de regeneração de stamina
- Regen Rate Ki (?): taxa de regeneração de ki

## Classes

As classes definem o multiplicador de cada atributo.

### Martial Artist

Classe mais balanceada.

- Melee Damage: 5% - 50 de dano com 1k em STR
- Defense: 10% - 100 e 20 armor com 1k em DEX
- Body: 100% - 1000 com 1k em CON
- Stamina: 200% - 2000 com 1k em ?
- Energy Power: 8% - 80 de dano com 1k em WIL 
- Max Ki: 400% - 4000 com 1k em SPI
- Max Skills: 100% +2
- Speed: 130%
- Regen Rate Body: 120%
- Regen Rate Stamina: 120%
- Regen Rate Energy: 120%
- Flying: 140%

### Spiritualist

Classe para melhor uso de ki.

- Melee Damage: 4% - 40 de dano com 1k em STR
- Defense: 10% - 100 e 20 armor com 1k em DEX
- Body: 90% - 900 com 1k em CON
- Stamina: 200% - 2000 com 1k em ?
- Ki Power: 9% - 90 de dano com 1k em WIL
- Max Ki: 600% - 6000 com 1k em SPI
- Max Skills: 100%
- Speed: 125%
- Regen Rate Body: 80%
- Regen Rate Stamina: 100%
- Regen Rate Energy: 200%
- Flying: 140%

### Warrior

Classe focada em combate corpo-a-corpo.

- Melee Damage: 6% - 60 de dano com 1k em STR
- Defense: 10% - 100 e 20 armor com 1k em DEX
- Body: 110% - 1100 com 1k em CON
- Stamina: 200% - 2000 com 1k em ?
- Ki Power: 8% - 80 de dano com 1k em WIL 
- Max Ki: 400% - 4000 com 1k em SPI
- Max Skills: 100%
- Speed: 125%
- Regen Rate Body: 150%
- Regen Rate Stamina: 200%
- Regen Rate Energy: 100%
- Flying: 140%

## Raças

Configurei cada raça como tendo um atributo em foco, levando em consideração suas peculiaridades assim como as outras raças.

### Saiyan

- Atributo em destaque: Strength +20%
- Multiplicador de poder da forma base: 80%

#### Habilidade Única: Zenkai

Após reviver, ganha um aumento de atributos de 7% DEX, 7% STR e 7% WIL, podendo ocorrer uma vez a cada 15 minutos e com duração de 10 minutos. 

#### Transformações

1. Base: -20%
2. Oozaru: +50%
3. Super Saiyan 1: +0%
4. Super Saiyan Grade 2: +10%
5. Super Saiyan Grade 3: +15%
6. Super Saiyan 2: +10%
7. Super Saiyan 3: +15%

### Half-Saiyan

- Atributo em destaque: Mind +10%
- Multiplicador de poder da forma base: 80%

#### Habilidade Única: Zenkai

Após reviver, ganha um adicional de atributos de 7% DEX, 7% STR e 7% WIL, podendo ocorrer uma vez a cada 15 minutos e com duração de 10 minutos.

#### Transformações

1. Base: -20%
2. Oozaru: +50%
3. Super Saiyan 1: +0%
4. Super Saiyan Grade 2: +10%
5. Super Saiyan Grade 3: +15%
6. Super Saiyan 2: +10%
7. Super Saiyan 3: +15%

### Namekian

- Atributo em destaque: Will Power +20%

#### Habilidade Única: Regeneration

O namekiano consegue regenerar sua vida ao carregar o ki (botão C por padrão) desde que a mesma esteja abaixo de 50% do valor total, podendo se estender até 80% do total.

#### Transformações

- Full: +10%
- Giant: +50%

### Arcosian

#### Atributos

- STR: 88%
- DEX: 88%
- CON: 88%
- WIL: 88%
- MND: 100%
- SPI: 100%

#### Habilidade Única: Power Points

Enquanto transformado em uma forma abaixo da forma final, e abaixo de 50% da liberação de poder, se ganha PP (power points). Power points multiplicam em 1% por ponto os atributos, desde que a liberação de poder esteja em 100%, ponto em que são gastos de acordo com o nível da transformação. Quanto mais fraca a forma anterior a forma final, mais PP se ganha com o tempo.

A raça arcosiana é a única em que a forma base (forma final) possui maestria a ser melhorada.

#### Transformações

- Form 0: -70%
- Form 1: -60%
- Form 2: -40%
- Form 3: -30%
- Form 4 (Base): +0%
- Form 5: +5%
- Ultimate: +20%

### Majin

#### Atributos

- STR: 90%
- DEX: 90%
- CON: 90%
- WIL: 90%
- MND: 100%
- SPI: 100%

#### Habilidades Únicas: Absorption e Regeneration

A partir do quarto nível da skill racial, o majin pode escolher absorver outros seres vivos em troca de ganhar pontos de absorção. Pontos de absorção sobem seu poder em 1% por ponto para um máximo de 100 pontos. Custa um terço da vida máxima para ser usada e apenas absorve seres 25% mais fracos. Importante lembrar que a absorção é perdida na morte.

Assim como o namekiano, o majin consegue se curar ao carregar o ki (botão C por padrão), porém ao custo de stamina.

#### Transformações

- Evil: +2%
- Full: +8%
- pure: +8%

### Human

- Atributo em destaque: Body +20%

#### Habilidade Única: Human Spirit

Ao chegar em 30% da vida, o humano ganha +10% CON e +10% DEX por 3 minutos, com cooldown de 10 minutos.

#### Transformações

1. Buffed: +8%
2. Full: +5%

## Skills

Por conveniência, a maioria das skills são ensinadas pelo Kami-sama no spawn da terra. Outras skills são ensinadas pelo senhor kaioh do norte

### Ensinadas por Kami-sama

- Fly = 600 TP, 5 MND: abilita o voo e melhora velocidade de voo
- Jump = 40 TP, 5 MND: melhora altura do pulo e reduz dano de queda em 100 blocos por nível
- Potential Unlock = 400 TP, 5 MND: dá a capacidade de exercer acima de 50% do poder
- Endurance = 150 TP, 10 MND: redução de dano extra
- Meditation = 250 TP, 10 MND: recupera ki ao carregar ou passivamente, de acordo com a opção configurada
- Ki Boost = 800 TP, 10 MND: melhora a reserva de ki em 1% por nível
- Ki Sense = 300 TP, 10 MND: dá a capacidade de sentir e comparar o poder de outros seres vivos (use com a tecla de função do scouter (F4 por padrão))
- Fusion = 3000 TP, 10 MND: funde dois players, com apenas um tomando o controle do corpo enquanto o outro apenas carrega o ki; cada nível melhora a chance de sucesso em 10%, que leva o nível de fusão de ambos players em consideração
- Dash = 50 TP, 5 MND: abilita o dash (feito com Ctrl + a/s/d) e melhora velocidade de corrida

### Ensinadas por kaioh do norte

- Fly = 600 TP, 5 MND: abilita o voo e melhora velocidade de voo
- Potential Unlock = 400 TP, 5 MND: dá a capacidade de exercer acima de 50% do poder
- Endurance = 150 TP, 10 MND: redução de dano extra
- Meditation = 250 TP, 10 MND: recupera ki ao carregar ou passivamente, de acordo com a opção configurada
- Ki Sense = 300 TP, 10 MND: dá a capacidade de sentir e comparar o poder de outros seres vivos (use com a tecla de função do scouter (F4 por padrão))
- Ki Protection = 700 TP, 10 MND: reduz o dano recebido ao custo de ki
- Ki Fist = 1000 TP, 10 MND: aumenta o dano corporal ao custo de ki; pode ser combado com Ki Infuse para armas feitas de ki que aumenta o dano físico
- Ki Infuse = 200 TP, 10 MND: aumenta o dano de projéteis (não contando ataques de ki) ao custo de ki; pode ser combado com Ki Fist para armas feitas de ki que aumenta o dano físico
- Defense Penetration = 600 TP, 10 MND: ignora a defesa do oponente em 1% por nível
- Instant Transmission = 5000 TP, 10 MND: teleporta o usuário e até mais pessoas até a entidade mirada, mesmo através de paredes, ou até um membro de seu grupo ao apertar do botão de função secundária (Alt por padrão) + M2
- Kaioken = 400 TP, 15 MND: transformação que multiplica o dano do usuário em até 250% mas apresenta risco de vida

## Técnicas de Ki

depois escrevo. da pra criar, upar e ensinar ataques de ki

## Maestria de transformações

Todas formas, exceto a base (com exceção a forma base de arcosiano), vão da maestria 0 até 10, com cada nível aumentando os atributos dados pela mesma em 1%, totalizando +10% de atributos com a maestria máxima. Para melhorar a maestria, basta utilizar a transformação.

O nível da skill racial aumenta em 0.5% ou 1% os atributos concedidos pelas formas, dependendo da raça.

## Trades

### Raimundo

- 1 Lodestone <- 1 Iron Crystal
- 1 par de Porata <- 2 Starmetal Ring + 2 Lapis Lazuli Block
- 1 Flat Stamp (Desh) <- 4 Rare Earth Ore Chunk
- 1 Charged Certus Quartz Crystal <- 1 Certus Quartz Crystal + 1 Potato Battery
- 2 Mustard Willow <- 1 Dispenser Canister: High-Performance Solvent
- 1 Katchin Shard <- 1 Australium Nugget
- 1 Namek Dragon Block <- 1 Dragon Block
- 1 Filhote de Francisco <- 1 Egg

### Bulma

- umas cápsula ai

## Outras Versões

- 
