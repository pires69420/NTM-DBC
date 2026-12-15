# DBC Info

1. [Atributos](#atributos)
2. [Classes](#classes)
3. [Raças](#raças)
4. [Skills](#skills)
5. [Técnicas de Ki](#técnicas-de-ki)
6. [Transformações](#transformações)
7. [Trades](#trades)

---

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

[Skills ensinadas por Kami-sama.](npcs.md#kami-sama)

[Skills ensinadas pelo senhor kaioh.](npcs.md#kaioh-do-norte)

## Técnicas de Ki

depois escrevo. da pra criar, upar e ensinar ataques de ki

## Maestria de transformações

Apenas transformações raciais estão disponíveis. Para obtê-las, melhore a skill racial na aba de skills. O nível da skill racial aumenta em 0.5% ou 1% os atributos concedidos pelas formas, dependendo da raça.

Todas formas, exceto a base (com exceção a forma base de arcosiano), vão da maestria 0 até 10, com cada nível aumentando os atributos dados pela mesma em 1%, totalizando +10% de atributos com a maestria máxima. Para melhorar a maestria, basta utilizar a transformação.
