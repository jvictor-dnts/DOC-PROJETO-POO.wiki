# Documentação do Projeto: **Labirinto Hacker em Python com Pygame**
---
## 1. Visão Geral <br>
- **Tecnologia Utilizada:** Python + Pygame.
 
- **Descrição**:  
Este jogo será em 2D, onde o jogador percorre um labirinto com um visual todo inspirado no mundo da tecnologia e das redes. Seu objetivo é ir coletando itens durante o caminho, até conseguir chegar ao destino final. Enquanto avança, o personagem está sempre ali, pensando em como encontrar uma saída, analisando cada caminho. A ideia que queremos transmitir com isso é aquela sensação de estar navegando pelo ciberespaço, buscando a melhor rota até o fim. Assim como na série "Como Vender Drogas Online (Rápido)", onde os personagens também tentavam, de várias maneiras, sair das vendas no mundo digital, procurando uma saída desse "labirinto" que eles mesmos criaram.

- **Objetivo**:
Desenvolver um jogo em 2D onde o foco é coletar pedidos em um labirinto e chegar à saída, estimulando o raciocínio do jogador e a tomada de decisão em um ambiente inspirado no ciberespaço. 


## 2. Descrição Prévia do Projeto

### O que é o *Labirinto Hacker*?
O jogador irá controlar um personagem que precisa navegar por uma rede virtual (deep web) em forma de labirinto. a missão é conseguir escapar de sistemas de rastreamento, coletar itens de proteção cibernética como (vpn, moedas virtuais, criptografia). se for pego aparecerá uma mensagem, e o respectivo jogador irá voltar para o começo.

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
* Sistema De Inimigos

## 2.2 Arquitetura do Código
```txt
labirinto_hacker/
├── main.py        # Ponto de entrada do jogo
├── game.py        # Lógica principal (estado, fases, loop)
├── maze.py        # Geração e estrutura do labirinto
├── player.py      # Lógica do personagem e interações
├── enemies.py     # Algoritmos de patrulhamento/rastreamento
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
* Movimentação dos personagens no mapa
* Criação da estrutura dos arquivos 

***Etapa 2: Mecânica do jogo (Mês 2)***
* implementação dos itens e inimigos
* lógica de colisões e limite no grid  
* lógica de pontuação


## 4.Requisitos Técnicos
## 4.1 Exemplo de dependências (requirements.txt)
pygame==