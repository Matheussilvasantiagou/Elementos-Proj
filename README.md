# Projeto 6 - Pong para Dois Jogadores

Implementação do jogo Pong para dois jogadores em Jack, conforme especificação do Projeto 6.

## Estrutura do Projeto

O projeto está organizado em módulos separados:

- **Main.jack** - Ponto de entrada do programa
- **PongGame.jack** - Classe principal que gerencia o jogo
- **Ball.jack** - Classe que representa a bola
- **Bat.jack** - Classe reutilizável que representa as barras (raquetes)

## Controles

- **Jogador 1 (Barra Inferior)**:
  - Setas Esquerda/Direita: movem a barra inferior

- **Jogador 2 (Barra Superior)**:
  - Teclas A/D: movem a barra superior

## Como Executar

### Pré-requisitos

Você precisa ter o compilador Jack e o sistema operacional Hack instalado. Este projeto faz parte do curso Nand2Tetris (Nand to Tetris).

### Passos para Executar

#### Opção 1: Usando o Jack Compiler (Recomendado)

1. **Abra o Jack Compiler** fornecido no curso Nand2Tetris

2. **Selecione o diretório do projeto**:
   - No Jack Compiler, clique em "Select Directory"
   - Navegue até: `/Users/matheussantiago/Documents/GitHub/Elementos Proj`
   - Selecione o diretório

3. **Compile o projeto**:
   - Clique no botão "Compile" no Jack Compiler
   - Isso gerará os arquivos `.vm` correspondentes para cada classe

4. **Execute no VM Emulator**:
   - Abra o **VM Emulator** do curso
   - Clique em "Load Program"
   - Navegue até o diretório do projeto e selecione o arquivo `Main.vm` (ou carregue todos os arquivos .vm)
   - Clique em "Run" para executar o programa

#### Opção 2: Usando o Hardware Simulator

1. **Compile primeiro** usando o Jack Compiler (passos 1-3 acima)

2. **Abra o Hardware Simulator**:
   - Carregue o arquivo de configuração do sistema Hack
   - Os arquivos `.vm` compilados serão executados no hardware simulado

### Estrutura de Arquivos Gerados

Após a compilação, você terá:
- `Main.vm`
- `PongGame.vm`
- `Ball.vm`
- `Bat.vm`

### Notas Importantes

- Certifique-se de que todos os arquivos `.jack` estão no mesmo diretório
- O Jack Compiler precisa encontrar todas as classes referenciadas
- Se houver erros de compilação, verifique a sintaxe dos arquivos `.jack`

## Funcionalidades Implementadas

✅ Dois jogadores humanos com controles independentes  
✅ Barra superior e inferior funcionais  
✅ Mecânica de rebote da bola  
✅ Colisão com as barras  
✅ Condições de derrota (bola ultrapassa a barra)  
✅ Tela de Game Over com identificação do jogador perdedor  
✅ Estrutura modular e código organizado  

## Regras do Jogo

- Os jogadores devem rebater a bola continuamente
- Se a bola ultrapassar a barra superior, o Jogador 2 perde
- Se a bola ultrapassar a barra inferior, o Jogador 1 perde
- A bola rebata nas paredes laterais e nas barras dos jogadores

## Notas Técnicas

- A tela tem dimensões de 512x256 pixels
- As barras têm 60 pixels de largura e 10 pixels de altura
- A bola tem 8x8 pixels
- A velocidade do jogo é controlada por um delay no loop principal

## Estrutura das Classes

### Bat.jack
Classe reutilizável para as barras. Contém métodos para:
- Movimentação (esquerda/direita)
- Desenho e apagamento
- Detecção de colisão com a bola

### Ball.jack
Classe da bola. Contém métodos para:
- Movimentação
- Rebote (horizontal e vertical)
- Detecção de colisão com paredes
- Verificação de saída da tela

### PongGame.jack
Classe principal do jogo. Gerencia:
- Loop principal do jogo
- Processamento de entrada do teclado
- Lógica de colisão
- Condições de vitória/derrota
- Exibição da tela de Game Over

### Main.jack
Ponto de entrada simples que cria e executa o jogo.

