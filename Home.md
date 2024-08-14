Claro! Aqui está uma documentação adequada para um wiki do GitHub para o seu projeto:

---

# Algoritmo Genético para Evolução de Flores

## Visão Geral

Este projeto utiliza um algoritmo genético para simular a evolução de flores ao longo de várias gerações. O algoritmo gera flores com características aleatórias e evolui a população ao longo do tempo, combinando e mutando características para melhorar a aptidão das flores. A evolução é visualizada através de uma animação que mostra a transformação das flores de geração para geração.

## Características

- **Características das Flores**:
  - Cores: `red`, `blue`, `yellow`, `purple`
  - Número de Pétalas: `3`, `5`, `7`
  - Tamanho das Pétalas: `0.1`, `0.15`, `0.2`
  - Forma das Folhas: `oval`, `lanceolada`, `cordiforme`

- **Funções Principais**:
  - **criar_flor()**: Gera uma flor aleatória com características escolhidas.
  - **calcular_aptidao(flor)**: Avalia a qualidade de uma flor com base em suas características.
  - **cruzar_flores(flor1, flor2)**: Cria uma nova flor combinando características de duas flores pais.
  - **mutar_flor(flor)**: Aplica mutações aleatórias às características de uma flor.
  - **desenhar_flor(ax, flor, pos_x, pos_y, mutacoes=None)**: Desenha uma flor em uma posição especificada e anota as mutações, se houver.
  - **gerar_quadros(populacao_inicial, geracoes)**: Cria os quadros da animação mostrando a evolução das flores ao longo das gerações.

## Instalação e Requisitos

Certifique-se de ter as seguintes bibliotecas Python instaladas:
- `matplotlib`
- `numpy`
- `opencv-python`

Você pode instalar essas bibliotecas usando o `pip`:
```bash
pip install matplotlib numpy opencv-python
```

## Execução

1. **Inicializar a População**: O código começa criando uma população inicial de flores com características aleatórias.
2. **Gerar Quadros**: A função `gerar_quadros` cria os quadros da animação para cada geração, desenhando flores e aplicando mutações e cruzamentos.
3. **Criar o Vídeo**: O vídeo resultante é gerado a partir dos quadros e salvo como um arquivo MP4.

### Exemplo de Execução
Para executar o script, basta rodá-lo com Python:

```bash
python nome_do_script.py
```

O vídeo da evolução das flores será salvo com o nome `evolucao_flores.mp4`.

## Estrutura do Código

- **Importações**: Importa as bibliotecas necessárias para a geração e visualização das flores.
- **Definições de Características**: Define os parâmetros que serão usados para gerar as flores.
- **Funções**: Implementa as funções necessárias para criar, avaliar, cruzar e mutar as flores, além de desenhá-las e gerar a animação.
- **Criação e Salvar Vídeo**: Gera a animação e salva o vídeo usando OpenCV.

## Contribuições

Se você deseja contribuir para este projeto, sinta-se à vontade para enviar pull requests ou abrir issues. Toda contribuição é bem-vinda!

## Licença

Este projeto está licenciado sob a [Licença MIT](LICENSE).


