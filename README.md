# Cubo Resolve

Resolvedor de cubo mágico para **2×2, 3×3, 4×4 e 5×5** que roda inteiro no navegador. É um único arquivo HTML: não precisa instalar nada, nem de servidor, nem de internet.

Você pinta as cores do seu cubo, clica em **Resolver** e segue a solução passo a passo, com o cubo 3D animando cada giro e o texto explicando o movimento em português.

## Como usar

1. Abra o `index.html` no navegador (Chrome, Edge ou Firefox).
2. Escolha o tamanho do cubo: 2×2, 3×3, 4×4 ou 5×5.
3. Segure o cubo na mão e pinte os adesivos como você os vê. Pinte na planificação ou clicando direto no cubo 3D. As teclas de 1 a 7 escolhem a cor.
4. Clique em **Resolver**.
5. Siga os passos com **Próximo** e **Anterior** (ou as setas ← →), ou clique em **Reproduzir** para ver tudo animado.

Mantenha o cubo na mesma posição durante toda a solução. A página diz qual face deve ficar para cima e qual de frente.

- **Cubos ímpares (3×3 e 5×5):** a orientação vem dos centros. Se o seu cubo tem as cores em outra posição, marque "Editar também o centro".
- **Cubos pares (2×2 e 4×4):** não têm centro fixo. A página descobre a orientação sozinha a partir das cores dos cantos.

## Funcionalidades

- **Quatro tamanhos:** 2×2, 3×3, 4×4 e 5×5, trocados com um botão.
- **Conferência das cores:**
  - avisa se falta pintar algum adesivo ou se uma cor aparece um número errado de vezes;
  - marca na tela as peças que não existem ou estão repetidas;
  - detecta cubos impossíveis de resolver: canto torcido, aresta virada ou duas peças trocadas, que acontecem quando o cubo foi desmontado e remontado errado.
- **Cubo 3D:** arraste para girar a visão; cada movimento da solução é animado.
- **Explicação em português:** por exemplo, "Gire a face direita (vermelha) 90° no sentido horário, olhando de frente para a face".
- **Giros manuais e sequências:** botões para cada face e um campo para digitar uma sequência como `R U R' U'`.
- **Embaralhar, Limpar e Cubo montado:** atalhos para testar e recomeçar.
- **Memória:** as cores pintadas ficam salvas no navegador, separadas por tamanho.

## Notação

| Escrita | Significado |
|---|---|
| `U` `D` `R` `L` `F` `B` | Face de cima, baixo, direita, esquerda, frente e trás, 90° no sentido horário |
| `'` (ex.: `R'`) | 90° no sentido anti-horário |
| `2` (ex.: `R2`) | 180° (meia-volta) |
| `Rw` ou `r` | As duas camadas da direita juntas (só no 4×4 e no 5×5) |
| `2R` | Só a segunda camada, logo atrás da face direita (só no 4×4 e no 5×5) |

O sentido horário é sempre olhando de frente para a face que gira.

## Desempenho

Medido em testes automáticos do resolvedor: 200 cubos 2×2, 10 de 3×3 e 40 de cada um dos tamanhos 4×4 e 5×5, todos resolvidos.

| Tamanho | Movimentos na solução | Tempo para resolver |
|---|---|---|
| 2×2 | 11 ou menos (o mínimo possível) | instantâneo |
| 3×3 | cerca de 16 a 21 | cerca de 1 s |
| 4×4 | cerca de 45 a 80 | cerca de 1 a 2 s |
| 5×5 | cerca de 105 a 125 | cerca de 2 a 3 s |

Na primeira vez que você resolve um 4×4 ou 5×5, a página leva alguns segundos a mais para montar as tabelas de busca. O cálculo roda em segundo plano (Web Worker), então a página não trava.

## Como funciona

- **2×2:** uma tabela com a distância de todos os 3.674.160 estados até o cubo montado. A solução é sempre a mais curta possível.
- **3×3:** algoritmo de duas fases de Kociemba. A primeira fase leva o cubo a um subgrupo mais simples e a segunda termina a montagem. A busca continua por cerca de 1 segundo atrás de soluções mais curtas.
- **4×4 e 5×5:** método de redução.
  1. Monta os centros em três etapas, com tabelas de busca e busca em feixe. A paridade das arestas já é corrigida nesta fase.
  2. Junta as arestas em pares usando sequências que não desmancham os centros.
  3. Resolve o resultado como se fosse um 3×3. No 4×4, uma sequência extra corrige a paridade de troca de duas arestas.

Ao final, a solução é simplificada: giros seguidos da mesma face são somados ou cancelados. Antes de mostrar a solução, a página confere que ela realmente monta o cubo.

## Estrutura do projeto

```
cubo_resolver/
├── index.html            o resolvedor completo (HTML, CSS e JavaScript num só arquivo)
├── README.md
└── pitch/                pitch de venda e Business Model Canvas
    ├── apresentacao.html os 15 slides numa página, para abrir no navegador
    ├── deck.json         ordem e seções dos slides
    ├── deck.css          estilo compartilhado
    └── slides/           um arquivo HTML por slide
```

Dentro do `index.html`:

- `cubeCore()`: o núcleo do 3×3, com geometria, validação das peças e o algoritmo de duas fases.
- `puzzle(N, K)`: o cubo N×N, com movimentos, validação e os resolvedores do 2×2, 4×4 e 5×5.
- O último `<script>`: a interface (planificação, cubo 3D, animação e passo a passo).

## Publicar no GitHub Pages

1. No GitHub, abra **Settings › Pages**.
2. Em **Source**, escolha a branch `main` e a pasta `/ (root)`.
3. Salve. O endereço aparece na mesma tela depois de alguns minutos.

## Limitações

- As soluções do 4×4 e do 5×5 são longas: o método prioriza resolver sempre, não achar a solução mais curta.
- As cores são pintadas à mão; ainda não há leitura pela câmera.
- Cubos maiores que 5×5 não são suportados.
