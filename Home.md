# Documentação do Projeto: **DataMaze Escape em Python com Pygame**
---
## 1. Visão Geral <br>
- **Tecnologia Utilizada:** Python + Pygame.
 
- **Descrição**:  
Um jogo 2D onde o jogador explora um labirinto cibernético, coletando itens e evitando armadilhas para chegar ao destino final. Este jogo é inspirado na série: "Como Vender Drogas Online (Rápido)" da Netflix, e com alguns conceitos do jogo "Pacman".

- **Objetivo**:
Desenvolver um jogo em 2D onde o foco é coletar pedidos em um labirinto e chegar à saída, estimulando o raciocínio do jogador e a tomada de decisão em um ambiente inspirado no ciberespaço. 


## 2. Descrição Prévia do Projeto

### O que é o *DataMaze Escape*?
O jogador irá controlar um personagem que precisa navegar por uma rede virtual (deep web) em forma de labirinto. a missão é conseguir escapar de sistemas de rastreamento, coletar itens de proteção cibernética como (vpn, moedas virtuais, criptografia). se for pego aparecerá uma mensagem, e o respectivo jogador irá voltar para o começo.

**Curiosidade:**
A deep web, inspiração para este jogo, é a parte da internet que não aparece nos mecanismos de busca e de díficil acesso, canto perfeito para se passar a dinâmica do jogo.

## 2.1 *Funcionalidades Principais* 
 ***Motor Do Jogo:***
* Geração do Labirinto
* Armadilhas e Rastreadores
* Itens Funcionais (vpn, firewall, moedas)
* Patrulhas e Múltiplas rotas com tempo-limite
* lógica de vitória

***Interface Gráfica:***
* Renderização do labirinto com visual de rede digital grid com tema cibernéticos (rede hacker)
* Exibição de status: vida, tempo, itens.
* Tela de ínicio, instruções, pausa, e fim de jogo

**Ideias Extras**
* Efeitos Sonoros (coletar itens, Quando For pego)
* Mais Armadilhas e vigilância em níveis Maiores
* Sistema de Ranking (tempo, e itens Coletados)
* Sistema De Inimigos (possibilidade de IA)

## 2.2 Arquitetura do Código
```txt
labirinto_hacker/
├── main.py        # Ponto de entrada do jogo
├── game.py        # Lógica principal (estado, fases, loop)
├── maze.py        # Geração e estrutura do labirinto
├── player.py      # Lógica do personagem e interações
├── enemies.py     # Algoritmos de patrulhamento/rastreamento
     ├── ia.py     # Implementação de inteligência artificial(sistema de inimigos)
├── items.py       # Definição dos itens e buffs
├── ui/
│   ├── render.py  # Renderização gráfica (elementos do labirinto)
│   └── sounds.py  # Gerenciamento de sons
├── utils/
│   ├── config.py  # Constantes visuais e de jogo
│   └── scores.py  # Sistema de pontuação e rankings
```
# ***3. Etapas de Entrega (Cronograma Detalhado)***

***

***Etapa 1: Protótipo Básico (Mês 1)***
* Implementação da geração do labirinto
* Renderização do labirinto na tela com visual grid
* Implementação do Personagem no Labirinto
* Movimentação dos personagens no mapa
* Criação da estrutura dos arquivos 

***Etapa 2: Mecânica do jogo (Mês 2)***
* Implementação dos itens e inimigos
* Lógica de colisões e limite no grid  
* Sistema de pontuação
* Teste básicos de jogabilidade

***Etapa 3: Polimento (Mês 3-4)***
* Tela de inicio, game over, pause
* Ranking de Pontuação (tempo) 
* Efeitos Sonoros e Música ambiente
* Ajustes De Níveis
* Adicionar easter egg
* Implementação do comando de voz

***Etapa 4: Teste e Entrega Final (Mês 5-6)***
* Correção De Bugs e Otimização
* Melhorias no comando de voz
* Teste de Usabilidade
* Revisão Geral e Documentação final


## 4.Requisitos Técnicos
## 4.1 Exemplo de dependências (requirements.txt)
`pygame == 2.6.0 ou 2.5.2` <br>
`numpy == 1.26.4 #Matriz do Labirinto`