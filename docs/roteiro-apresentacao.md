# Roteiro de Apresentação Acadêmica: Anime RPG Gacha System

Este guia foi elaborado para ajudar você a apresentar o projeto ao seu professor de **Programação Orientada a Objetos (POO)**. Ele detalha exatamente como o código atende a cada um dos critérios de avaliação exigidos, fornecendo trechos de código e justificativas conceituais fortes.

---

## 1. Introdução à Arquitetura do Projeto
**O que falar para o professor:**
> "Para este trabalho, estruturamos o projeto utilizando uma **arquitetura em 3 camadas** bem definida, o que facilita a separação de responsabilidades (Separation of Concerns). Temos a camada de **Apresentação (Client)** com a interface Swing, a camada de **Protocolo/Comunicação (API)** com sockets TCP, e a camada de **Regras de Negócio (Server)**. Essa divisão garante que as regras do jogo e do gacha rodem de forma centralizada no servidor, protegendo o estado dos dados contra manipulações no cliente."

---

## 2. Aplicação dos Pilares de Orientação a Objetos

### A. Abstração
**O que falar para o professor:**
> "Utilizamos classes abstratas para definir modelos gerais que não podem ser instanciados de forma isolada, servindo puramente como moldes estruturais."
* **No código:** 
  * [BaseEntity](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/abstracts/BaseEntity.java) define os atributos e comportamentos comuns a qualquer entidade do jogo (como ID único do tipo UUID e timestamp de criação).
  * [Character](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/abstracts/Character.java) e [InventoryItem](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/abstracts/InventoryItem.java) herdam de `BaseEntity` e adicionam propriedades abstratas de domínio. Por exemplo, o método `describeYourself()` é abstrato na classe base e obriga a implementação de uma descrição textual específica.

### B. Herança
**O que falar para o professor:**
> "Aplicamos a herança de maneira estrita onde há um relacionamento claro de generalização e especialização ('é um'), evitando o acoplamento desnecessário."
* **No código:**
  * **Especialização de Personagens:** [Hero](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/characters/Hero.java) (com atributos de constelação e tipo de arma), [Support](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/characters/Support.java) (com cura) e [Antagonist](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/characters/Antagonist.java) (com propriedades de Raid Boss) herdam diretamente de `Character`.
  * **Especialização de Itens:** [Weapon](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/items/Weapon.java), [Artifact](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/items/Artifact.java) e [Relic](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/items/Relic.java) herdam diretamente de `InventoryItem`.

### C. Polimorfismo
**O que falar para o professor:**
> "O polimorfismo ocorre de duas formas principais: Sobrescrita de métodos (Overriding) para comportamentos específicos, e Polimorfismo Dinâmico ao lidar com coleções genéricas."
* **No código:**
  * **Sobrescrita de Métodos:** O método `generateReport()` em `Character` é estendido e especializado em `Hero` e `Support` através da chamada `super.generateReport()`, adicionando dados exclusivos daquela subclasse.
  * **Uso Polimórfico:** A classe [Inventory](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/player/Inventory.java) manipula mapas polimórficos de `Map<String, Character>` e `Map<String, InventoryItem>`. Isso permite que o inventário adicione ou remova qualquer tipo de personagem (`Hero`, `Support`) ou item (`Weapon`, `Artifact`) sem precisar conhecer a classe de implementação concreta.

### D. Encapsulamento
**O que falar para o professor:**
> "Nenhum atributo das nossas classes de dados ou lógica é público. Protegemos o estado dos objetos expondo apenas métodos de acesso (getters) e controle controlado (setters/métodos de ação) com validações internas."
* **No código:**
  * Na classe [Player](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/model/player/Player.java), os atributos como `gems` and `pityCounter` são `private`. O estado das gemas do jogador só pode ser alterado de duas maneiras seguras: `addGems(int)` ou `spendGems(int)`. O método `spendGems` possui uma validação que impede que o saldo fique negativo, lançando uma exceção de domínio se o saldo for insuficiente.

---

## 3. Tratamento de Erros e Robustez (Resiliência)
**O que falar para o professor:**
> "Criamos uma hierarquia dedicada de exceções customizadas herdando diretamente de `Exception` (exceções checadas) para lidar com falhas de domínio. O sistema é robusto e não quebra com entradas inválidas ou estados incoerentes."
* **No código:**
  * [GachaBaseException](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/exception/GachaBaseException.java) é a classe pai abstrata das exceções do jogo, que gerencia códigos de erro (`errorCode`) e o horário em que o erro ocorreu (`errorTime`).
  * As subclasses concretas tratam cenários do jogo:
    * `InsufficientGemsException` (erro de saldo insuficiente).
    * `InventoryFullException` (erro de limite de capacidade do inventário).
    * `DuplicateCharacterException` (usada internamente para redirecionar um personagem repetido para o sistema de upgrade de Constelações em vez de travar o jogo).
  * Na camada de controle ([GameEngine](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/engine/GameEngine.java)), as exceções são devidamente capturadas em blocos `try-catch`. Se o inventário estiver cheio durante uma invocação, por exemplo, o sistema intercepta o erro de forma silenciosa para o usuário final, permitindo que a interface gráfica mostre o resultado do sorteio sem que o servidor de sockets sofra um travamento de thread.

---

## 4. Padrões de Projeto (Design Patterns)
**O que falar para o professor:**
> "Para resolver a instanciação polimórfica de itens e personagens sorteados pelo gacha, implementamos o padrão de projeto **Factory Method** combinado com Generics do Java."
* **No código:**
  * A interface genérica [SummonFactory<T>](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/factory/SummonFactory.java) define o contrato `create(Rarity)`.
  * As fábricas concretas [CharacterFactory](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/factory/CharacterFactory.java), [WeaponFactory](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/factory/WeaponFactory.java) e [ArtifactFactory](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/factory/ArtifactFactory.java) implementam essa interface para encapsular as regras complexas de geração aleatória e parametrização dos objetos.
  * O [GachaSystem](file:///d:/Ciência%20da%20computação/fase%205/Programação%20Orientada%20a%20Objetos%20-%20Clayton/Jogo%20em%20kotlin/modelo%201/anime-rpg-gacha-system-main/src/server/service/GachaSystem.java) depende apenas das fábricas genéricas e do contrato comum, garantindo o baixo acoplamento.

---

## 5. Padrões de Código e Legibilidade
**O que falar para o professor:**
> "Seguimos estritamente as convenções de desenvolvimento Java: nomeação de classes em PascalCase, métodos e variáveis locais em mixedCamelCase (com o primeiro caractere minúsculo) e constantes em UPPER_SNAKE_CASE. O código foi totalmente desenvolvido em inglês por ser a convenção universal da tecnologia."

* **Exemplos de Classes:** `GachaGameServer`, `InventoryManager`, `InsufficientGemsException`.
* **Exemplos de Métodos:** `performSummon()`, `calculatePowerLevel()`, `upgradeConstellation()`.
* **Exemplos de Variáveis:** `pityCounter`, `softPityCounter`, `mysticalPower`.
* **Exemplos de Constantes:** `LEGENDARY_RATE`, `HARD_PITY`, `PORT`.
