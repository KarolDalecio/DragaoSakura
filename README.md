# 🐉 Dragão Sakura — 桜龍

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Java2D](https://img.shields.io/badge/Rendering-Java2D-blue)
![FFmpeg](https://img.shields.io/badge/Export-FFmpeg-green?logo=ffmpeg)
![Resolution](https://img.shields.io/badge/Resolution-1344×756-purple)

Uma composição de arte digital que une a imponência de um dragão oriental à delicadeza das cerejeiras sob a luz da lua. A cena explora o contraste entre força e serenidade por meio de caracteres, pontos e partículas coloridas.

O projeto transforma uma imagem de referência em uma animação 2D utilizando Java, processamento de pixels e técnicas de renderização procedural.

## Preview

<p align="center">
  <img src="preview.gif" alt="Animação do Dragão Sakura em ASCII" width="100%">
</p>

## Estilos visuais

| ASCII | Pontilhismo | Areia |
| :---: | :---: | :---: |
| ![ASCII](ascii.png) | ![Pontilhismo](pontilhismo.png) | ![Areia](areia.png) |
| Caracteres coloridos | Pontos de densidade variável | Grãos com distribuição irregular |

- **ASCII:** conversão da luminância dos pixels em caracteres monoespaçados de diferentes densidades, preservando as cores da composição.
- **Pontilhismo:** reconstrução visual por pontos coloridos cujo tamanho varia conforme a luminosidade.
- **Areia:** partículas finas com deslocamentos pseudoaleatórios determinísticos, produzindo uma textura granular estável.

## Animação

- Movimento lento e localizado da cauda do dragão.
- 100 pétalas de cerejeira com trajetórias individuais.
- 24 partículas luminosas com brilho pulsante.
- Ciclo de animação de 20 segundos, com reprodução contínua.
- Alternância entre os três estilos em tempo real.

## Tecnologias

- **Java 17+** — lógica e processamento da animação.
- **Java2D / AWT** — renderização de caracteres, pontos e partículas.
- **Swing** — interface gráfica e controles de reprodução.
- **BufferedImage / ImageIO** — manipulação de pixels e exportação de imagens.
- **FFmpeg** — codificação de GIF e MP4.

## Executando o projeto

### Requisitos

- JDK 17 ou superior.
- FFmpeg disponível no PATH (somente para exportação de GIF e MP4).

Abra o terminal na raiz do projeto e execute:

```powershell
javac --release 17 DragaoSakura.java
java DragaoSakura
```

A animação será exibida em uma janela gráfica. Não é necessário Maven, Gradle ou bibliotecas Java externas.

### Controles

| Tecla | Ação |
| :---: | --- |
| `1` | ASCII |
| `2` | Pontilhismo |
| `3` | Areia |
| `Espaço` | Pausar / continuar |
| `S` | Salvar o quadro atual em `snapshot.png` |
| `Esc` | Fechar a janela |

## Exportação

A exportação é executada separadamente da interface gráfica. Selecione o formato e o estilo pelo terminal.

| Estilo | PNG | GIF | MP4 |
| --- | --- | --- | --- |
| ASCII | `java DragaoSakura png 1` | `java DragaoSakura gif 1` | `java DragaoSakura mp4 1` |
| Pontilhismo | `java DragaoSakura png 2` | `java DragaoSakura gif 2` | `java DragaoSakura mp4 2` |
| Areia | `java DragaoSakura png 3` | `java DragaoSakura gif 3` | `java DragaoSakura mp4 3` |

Os arquivos são salvos na raiz do projeto com o nome do estilo, como `ascii.mp4`, `pontilhismo.gif` ou `areia.png`. Arquivos de exportação com o mesmo nome podem ser sobrescritos.

### Especificações de saída

| Propriedade | Valor |
| --- | --- |
| Resolução PNG / MP4 | 1344 × 756 (16:9) |
| Resolução GIF | 896 × 504 |
| FPS MP4 | 30 |
| FPS GIF | 15 |
| Duração | 20 segundos |
| Codec MP4 | H.264 / YUV420p |
| Qualidade MP4 | CRF 18 |
| Loop GIF | Infinito |

## Implementação

A imagem de referência, incorporada em Base64 no código Java, é decodificada em memória e carregada em um buffer RGB. A cada quadro, uma máscara espacial delimita a região da cauda, onde funções senoidais e interpolação de pixels produzem uma deformação suave. O restante da composição permanece estável.

Em seguida, o renderizador amostra os pixels e reconstrói a cena de acordo com o estilo selecionado. As pétalas e partículas luminosas são desenhadas sobre essa camada, com posições e transparências calculadas em função do tempo.

A animação utiliza deformação localizada de uma imagem 2D, não um modelo tridimensional articulado. As pétalas já presentes na referência permanecem estáticas; as novas pétalas são animadas proceduralmente.

## Estrutura do projeto

```text
DragaoSakura/
├── DragaoSakura.java
├── preview.gif
├── ascii.png
├── pontilhismo.png
├── areia.png
├── README.md
└── .gitignore
```

A imagem original está incorporada no código-fonte em Base64, sem necessidade de arquivos de imagem externos. Apenas `DragaoSakura.java` é necessário para executar; FFmpeg é necessário para exportar GIF e MP4.

---

<p align="center"><i>Entre a força do dragão e a fragilidade das flores, o movimento encontra sua própria serenidade.</i></p>
