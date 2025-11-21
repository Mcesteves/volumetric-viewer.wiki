## 1. Requisitos Funcionais

### **RF-001 - Carregamento de volume**

**Descrição:**
O sistema deve permitir carregar arquivos volumétricos nos formatos RAW e NHDR.

**Entradas:** Arquivo volumétrico.

**Processamento:** Leitura, normalização e armazenamento do volume em memória.

**Saídas:** Volume exibido na área de visualização.

**Critérios de Aceitação:**

* Dado que o usuário seleciona um arquivo válido, quando ele confirma o carregamento, então o volume deve ser exibido.
---
### **RF-002 - Navegação e rotação do volume**

**Descrição:**
O usuário deve poder rotacionar, transladar e aproximar/afastar o volume 3D.

**Critérios de Aceitação:**

* Movimentos devem ser aplicados em tempo real.
* Não deve ocorrer travamento durante interações.
---
### **RF-003 - Escolha de modo de visualização**

**Descrição:**
O sistema deve permitir que o usuário escolha entre dois modos de visualização: Visualização por Escolha de Isovalor ou Visualização por Função de Transferência.

**Critérios de Aceitação:**
* A alteração de modo de visualização deve refletir imediatamente na renderização.
* A visualização mostrada deve ser coerente com a opção mostrada na tela.
---
### **RF-004 - Visualização por Escolha de Isovalor**

**Descrição:**
O sistema deve oferecer um modo de visualização que permite que o usuário visualize o volume em uma cor sólida para um determinado intervalo de isovalores.

**Critérios de Aceitação:**

* Dado que o usuário seleciona um arquivo válido, quando ele confirma o carregamento, então o volume deve ser exibido em uma única cor para um ntervalo determinado de isovalores.
---
### **RF-005 - Escolha de cor para visualização em cor sólida**

**Descrição:**
O sistema deve permitir que o usuário possa alterar a cor em que o volume será renderizado atráves de um seletor de cor na interface.

**Critérios de Aceitação:**

* As alterações devem refletir imediatamente na renderização.
* A cor em que o volume é renderizado deve ser a definida pelo usuário.
---
### **RF-006 - Escolha de limite inferior de isovalor**

**Descrição:**
O sistema deve permitir que o usuário possa alterar, na interface, o limite inferior do isovalor que será usado como critério para renderizar os texels do volume.

**Critérios de Aceitação:**

* As alterações devem refletir imediatamente na renderização.
* Os texels renderizados devem ter seu isovalor correspondente maior que o isovalor definido pelo usuário.
---
### **RF-007 - Escolha de limite superior de isovalor**

**Descrição:**
O sistema deve permitir que o usuário possa alterar, na interface, o limite superior do isovalor que será usado como critério para renderizar os texels do volume.

**Critérios de Aceitação:**

* As alterações devem refletir imediatamente na renderização.
* Os texels renderizados devem ter seu isovalor correspondente menor que o isovalor definido pelo usuário.

---
### **RF-008 - Modo de visualização via função de transferencia**

**Descrição:**
O sistema deve oferecer um modo de visualização que permite que o usuário visualize o volume com uma função de transferência aplicada.

**Critérios de Aceitação:**
* A renderização deve refletir a função de transferência fornecida.

---

### **RF-009 - Importação de arquivo de função de transferência**

**Descrição:**
O sistema deve permitir que o usuário importe uma função de transferência no formato ".tfl".

**Entradas:** Arquivo de função de transferência.

**Processamento:** Leitura e passagem de valores para o shader.

**Saídas:** Volume exibido na área de visualização.

**Critérios de Aceitação:**

* Dado que o usuário seleciona um arquivo válido e há um volume carregado, então o volume deve ser exibido.
* Caso um arquivo inválido seja fornecido, o sistema deve emitir mensagem clara e continuar funcional. 
---
### **RF-010 - Exportação de arquivo de função de transferência**

**Descrição:**
O sistema deve permitir que o usuário exporte uma função de transferência no formato ".tfl".

**Entradas:** Função de transferência em uso no visualizador.

**Saídas:** Arquivo de função de transferência.

**Critérios de Aceitação:**

* Dado que há um volume carregado e uma função de transferência definida, então o arquivo deve ser gravado.
* Caso ocorra algum erro durante a gravação, o sistema deve emitir uma mensagem clara e continuar funcional. 
---
### **RF-011 - Criação de função de transferência**

**Descrição:**
O sistema deve permitir que o usuário crie uma função de transferência pela interface, definindo seus pontos".

**Critérios de Aceitação:**

* Dado que há um volume carregado e uma função de transferência definida, a renderização deve estar de acordo.
---
### **RF-012 - Edição de função de transferência**

**Descrição:**
O sistema deve permitir que o usuário modifique uma função de transferência pela interface, redefinindo seus pontos".

**Critérios de Aceitação:**

* Dado que há um volume carregado e uma função de transferência definida, a renderização deve estar de acordo.
---
### **RF-013 - Definição de Gradiente de Cores**

**Descrição:**
O sistema deve permitir que o usuário escolha o gradiente de cores a ser utilizado na visualização por função de transferência".

**Critérios de Aceitação:**

* Dado que há um volume carregado e uma função de transferência definida, a renderização deve estar de acordo com a opção de gradiente escolhida pelo usuário.

## 2.  Requisitos Não-Funcionais

### **RNF-001 - Usabilidade - Interface**

**Descrição:**
A interface deve ser intuitiva e simples de navegar.

**Métrica:**

* Novo usuário deve conseguir carregar e visualizar um volume em até 2 minutos.

---

### **RNF-002 - Confiabilidade - Tolerância a falhas**

**Descrição:**
O sistema deve lidar com arquivos inválidos sem travar.

**Métrica:**

* Em caso de erro, deve emitir mensagem clara e continuar funcionando.

---

## 3. Regras de Negócio

### **RN-001 - Integridade dos dados**

Volume carregado nunca deve ser alterado pelo sistema; apenas visualizado.

### **RN-002 - Formato de gravação**

Os arquivos que registram as funções de transferência devem ser gravados com a extensão ".tfl".

## 4. A arquitetura do sistema

## 4.1 Visão Geral

A arquitetura do sistema é modular e envolve componentes responsáveis pela manipulação e exibição dos dados volumétricos, normalização, gerenciamento de shaders e texturas, além da integração com a interface gráfica do usuário (GUI). A conexão entre o renderizador e a GUI permite uma interação fluida e flexível para o usuário, garantindo que a visualização do volume 3D seja ajustável em tempo real.

Este sistema modular e extensível facilita futuras melhorias, como a adição de novos modos de visualização ou a integração com novos tipos de dados volumétricos.

## 4.2 Componentes Principais
### 4.2.1 Leitura e Normalização de Dados Volumétricos
---
### Classe `NHDRReader`

A classe `NHDRReader` é responsável por ler arquivos de cabeçalho **NHDR** (Nearly Raw Raster Data Header) e seus arquivos de dados **RAW** associados, extraindo os metadados e os dados volumétricos para a memória.

Ela é capaz de processar tanto o arquivo de cabeçalho `.nhdr` quanto o arquivo de dados binários `.raw` correspondente, utilizando a classe `RawParser` para carregar os dados binários.

A classe valida as dimensões do volume, o espaçamento dos voxels e o tipo de dado durante o processo de leitura.


### Métodos e Atributos

#### Métodos Internos

* **`_load_nhdr()`**: Carrega o arquivo NHDR, analisa os metadados e lê o arquivo RAW correspondente.
* **`_parse_dimension(header)`**: Analisa e valida o campo `dimension` do cabeçalho NHDR.
* **`_parse_data_file(header)`**: Resolve o caminho absoluto para o arquivo RAW associado.
* **`_parse_spacing(header)`**: Extrai o espaçamento dos voxels a partir do campo `space directions`.
* **`_parse_sizes(header)`**: Extrai as dimensões (tamanho) do volume a partir do campo `sizes`.
* **`_parse_data_type(header)`**: Extrai o tipo de dado do volume e mapeia para o tipo de dado correspondente (`DataType`).

#### Propriedades Públicas

* **`dimension`**: Retorna o número de dimensões do volume.
* **`spacing_x`**, **`spacing_y`**, **`spacing_z`**: Retornam o espaçamento dos voxels nas direções X, Y e Z, respectivamente.
* **`dim_x`**, **`dim_y`**, **`dim_z`**: Retornam o número de voxels ao longo dos eixos X, Y e Z, respectivamente.
* **`d_type`**: Retorna o tipo de dado do volume (e.g., `DataType.UINT8`, `DataType.FLOAT32`).
* **`data`**: Retorna os dados volumétricos carregados a partir do arquivo RAW como um array NumPy.
* **`data_file_path`**: Retorna o caminho absoluto para o arquivo de dados RAW associado.
* **`shape`**: Retorna a forma do volume como uma tupla `(dim_x, dim_y, dim_z)`.
* **`spacing`**: Retorna uma tupla com o espaçamento dos voxels `(spacing_x, spacing_y, spacing_z)`.

### Exceções

* **`FileNotFoundError`**: Levantada se o arquivo NHDR ou o arquivo RAW associado não forem encontrados.
* **`ValueError`**: Levantada se algum campo de metadado obrigatório estiver ausente ou for inválido (e.g., dimensões incorretas, tipo de dado inválido, etc.).

---
### Classe `RawReader`

A classe `RawReader` é responsável por ler e armazenar dados volumétricos a partir de arquivos binários `.raw`. Ela utiliza internamente a classe `RawParser` para carregar os dados binários e extrair seus metadados.

### Métodos e Atributos
#### Métodos Internos

* **`_load_raw()`**: Carrega os dados volumétricos do arquivo `.raw`, valida o caminho do arquivo, e inicializa os metadados como dimensões, tipo de dado e espaçamento entre voxels.

#### Propriedades Públicas

* **`dimension`**: Retorna o número de dimensões do volume (sempre 3).
* **`spacing_x`**, **`spacing_y`**, **`spacing_z`**: Retornam o espaçamento dos voxels nas direções X, Y e Z, respectivamente. Esses valores são fixos em 1.0 para todos os volumes carregados.
* **`dim_x`**, **`dim_y`**, **`dim_z`**: Retornam o número de voxels ao longo dos eixos X, Y e Z, respectivamente.
* **`d_type`**: Retorna o tipo de dado do volume (e.g., `DataType.UINT8`, `DataType.FLOAT32`).
* **`data`**: Retorna os dados volumétricos carregados a partir do arquivo `.raw` como um array NumPy.
* **`shape`**: Retorna a forma do volume como uma tupla `(dim_x, dim_y, dim_z)`.
* **`spacing`**: Retorna uma tupla com o espaçamento dos voxels `(spacing_x, spacing_y, spacing_z)`.

### Exceções

* **`FileNotFoundError`**: Levantada se o arquivo `.raw` não for encontrado.
* **`NameError`**: Levantada se o nome do arquivo não seguir a convenção esperada.
* **`ValueError`**: Levantada se o tamanho do arquivo não corresponder às dimensões inferidas.

---
### Classe `RawParser`

A classe `RawParser` é responsável por carregar arquivos binários `.raw` que contêm dados volumétricos. Ela utiliza a convenção de nomenclatura do arquivo para inferir as dimensões do volume e o tipo de dado.

O nome do arquivo deve seguir o formato: `{X}x{Y}x{Z}_{DATATYPE}.raw`, onde `X`, `Y`, e `Z` são as dimensões do volume e `DATATYPE` é o tipo de dado (e.g., `uint8`, `float32`).

Exemplo de nome de arquivo válido: `128x128x64_uint8.raw`.

### Métodos e Atributos

#### Métodos

* **`__init__(file_path: str)`**: Inicializa o parser com o caminho para o arquivo `.raw`. O nome do arquivo deve seguir a convenção `{X}x{Y}x{Z}_{DATATYPE}.raw`. Se o nome do arquivo for inválido, um erro `NameError` será gerado.

* **`read_data()`**: Lê o arquivo `.raw` e retorna os dados volumétricos como um array NumPy. Verifica se o tamanho do arquivo corresponde às dimensões inferidas do nome do arquivo. Caso o arquivo não seja encontrado ou o tamanho dos dados não corresponda ao esperado, serão geradas exceções.

### Propriedades

* **`data`**: Retorna os dados volumétricos carregados como um array NumPy. Caso os dados não tenham sido carregados, retorna `None`.

* **`dim_x`**, **`dim_y`**, **`dim_z`**: Retornam as dimensões do volume ao longo dos eixos X, Y e Z, respectivamente.

* **`shape`**: Retorna a forma do volume como uma tupla `(dim_x, dim_y, dim_z)`.

* **`d_type`**: Retorna o tipo de dado do volume (e.g., `DataType.UINT8`, `DataType.FLOAT32`).

* **`file_path`**: Retorna o caminho para o arquivo `.raw`.

### Exceções

* **`NameError`**: Levantada se o nome do arquivo não seguir a convenção esperada.
* **`FileNotFoundError`**: Levantada se o arquivo `.raw` não for encontrado no caminho especificado.
* **`ValueError`**: Levantada se o tamanho dos dados lidos não corresponder ao tamanho esperado com base nas dimensões inferidas.
---
### Classe `VolumeNormalizer`

A classe `VolumeNormalizer` fornece funcionalidades para normalizar os dados volumétricos, tanto em relação à intensidade dos valores (entre 0 e 1) quanto às coordenadas espaciais. Ela permite que tanto a intensidade dos dados quanto a escala espacial com base nas dimensões físicas do volume sejam ajustadas.

### Métodos

`normalize(sizes: tuple[int, int, int], spacings: tuple[float, float, float], data: np.ndarray) -> tuple[np.ndarray, tuple[float, float, float]]`: Normaliza os valores de intensidade dos dados volumétricos e calcula os fatores de escala espacial para o volume.

- **Parâmetros**:
  - `sizes`: Tupla contendo as dimensões do volume `(dim_x, dim_y, dim_z)`.
  - `spacings`: Tupla contendo os espaçamentos (tamanho do voxel) para cada eixo `(spacing_x, spacing_y, spacing_z)`.
  - `data`: Array NumPy contendo os dados volumétricos a serem normalizados.

- **Retorna**:
  - `normalized_data`: Dados normalizados com intensidade entre 0 e 1.
  - `scale_factors`: Fatores de normalização para cada eixo, representando a escala espacial.

### Como Funciona

1. **Normalização de Intensidade**: A função `normalize` ajusta os valores de intensidade dos dados para o intervalo [0, 1].

2. **Cálculo de Escala Espacial**: A função também calcula o tamanho físico do volume, multiplicando as dimensões do volume pelas distâncias de espaçamento de cada eixo. Após calcular o tamanho físico de cada eixo, a função calcula um fator de escala uniforme para ajustar o volume ao maior tamanho físico, garantindo que o volume seja escalonado de forma uniforme.

### Exceções

* **`ValueError`**: Pode ocorrer se os dados fornecidos forem inadequados para a normalização, como quando a diferença entre o valor máximo e mínimo dos dados for zero (isto é, se todos os valores no volume forem iguais).
---
### 4.2.2 Gerenciamento e Renderização do Volume 3D
---
### Classe `Volume`

A classe `Volume` representa um conjunto de dados volumétricos 3D normalizados e o gerencia como uma textura 3D do OpenGL. Ela é projetada para lidar com dados volumétricos, realizando a normalização e carregamento para a memória da GPU como uma textura 3D.

### Métodos e Atributos

#### Métodos

* **`__init__(raw_data: np.ndarray, sizes: tuple[int, int, int], spacings: tuple[float, float, float]) -> None`**: Inicializa a classe `Volume` normalizando os dados volumétricos brutos.

* **`upload_to_gpu() -> None`**: Faz o upload dos dados normalizados para a GPU como uma textura 3D. Caso uma textura já tenha sido carregada anteriormente, ela será deletada antes de carregar a nova textura.

* **`bind(texture_unit: int = 0) -> None`**: Faz o bind da textura 3D para a unidade de textura especificada.

* **`unbind() -> None`**: Desvincula a textura 3D da unidade de textura ativa.

* **`delete() -> None`**: Exclui a textura da memória da GPU, se ela existir, liberando recursos. O `texture_id` é resetado para `None` após a exclusão.

#### Propriedades

* **`sizes` -> tuple[int, int, int]**: Retorna as dimensões do volume (x, y, z).

* **`scale_factors` -> tuple[float, float, float]**: Retorna os fatores de escala usados para ajustar os dados volumétricos aos espaçamentos físicos dos voxels.

---
### Classe `Renderer`

A classe `Renderer` é responsável por renderizar um volume 3D utilizando OpenGL. Ela depende de um volume carregado como uma textura, que pode ser atualizado a qualquer momento, permitindo que o `Renderer` desenhe diferentes volumes 3D conforme necessário. A renderização do volume é feita com o uso de um cubo unitário, e a textura é aplicada sobre esse cubo durante o processo de renderização.

Os principais passos para renderizar um volume são:

1. **Inicialização:** O shader é carregado e o cubo unitário é configurado.
2. **Upload da textura:** O volume 3D é carregado como uma textura no OpenGL.
3. **Renderização:** O cubo é desenhado, e a textura do volume é aplicada a ele.

### Métodos e Atributos

#### Métodos

* **`__init__(shader_program: int) -> None`**: Inicializa o `Renderer` configurando o shader e criando o Vertex Array Object (VAO) necessário para renderizar um cubo unitário.

* **`_create_cube_vao() -> int`**: Cria os buffers necessários para renderizar um cubo unitário em 3D. Esse método cria e configura o VAO, Vertex Buffer Object (VBO) e Element Buffer Object (EBO) para desenhar um cubo usando OpenGL. O cubo é composto por 8 vértices e 12 triângulos (36 índices).

  **Retorna:**
  O ID do Vertex Array Object (VAO) gerado para o cubo.

* **`render() -> None`**: Renderiza o volume utilizando o shader atual e a textura 3D do volume.

* **`update_volume(new_volume: Volume) -> None`**: Atualiza o `Renderer` para usar um novo volume. Deleta o volume anterior, se houver, e carrega o novo volume.

#### Propriedades

* **`scale_factors` -> tuple[float, float, float]**: Retorna os fatores de escala associados ao volume atual, ou `(1.0, 1.0, 1.0)` se não houver volume carregado.
---
### Classe `ShaderProgram`

A classe `ShaderProgram` é responsável por carregar, compilar, vincular e gerenciar um programa de shader GLSL (OpenGL Shading Language). Ela facilita o uso de shaders para renderização 3D em OpenGL, incluindo a definição de variáveis uniformes e a limpeza segura dos recursos da GPU.

### Métodos e Atributos

#### Métodos

* **`__init__(vertex_shader_path: str, fragment_shader_path: str) -> None`**: Inicializa o `ShaderProgram` carregando e compilando os shaders de vértice e fragmento a partir dos caminhos de arquivo fornecidos.

* **`_read_shader_source(path: str) -> str`**:Lê o código-fonte GLSL de um arquivo.

* **`_compile_shader(source: str, shader_type: int) -> int`**: Compila um shader a partir de seu código-fonte GLSL.

* **`_create_program() -> None`**: Compila os shaders de vértice e fragmento e os vincula em um programa OpenGL.

* **`use() -> None`**: Ativa este programa de shader para renderização.

* **`stop() -> None`**: Desativa o programa de shader ativo.

* **`get_uniform_location(name: str) -> int`**: Retorna a localização da variável uniforme, ou `-1` se a variável não for encontrada.

* **`set_uniform1i(name: str, value: int) -> None`**: Define o valor de uma variável uniforme do tipo `int`no programa de shader.

* **`set_uniform1f(name: str, value: float) -> None`**: Define o valor de uma variável uniforme do tipo `float`no programa de shader.

* **`set_uniform_vec3(name: str, vec3) -> None`**: Define o valor de uma variável uniforme do tipo `vec3` no programa de shader.

* **`set_uniform_mat4(name: str, matrix) -> None`**: Define o valor de uma variável uniforme do tipo `mat4` (matriz 4x4) no programa de shader.

* **`delete() -> None`**: Deleta o programa de shader da memória da GPU.

### Exceções

* **`FileNotFoundError`**: Levantada se qualquer um dos arquivos de shader (vertex ou fragment) não for encontrado durante a leitura.
* **`RuntimeError`**: Levantada em caso de erro na compilação do shader ou na vinculação do programa de shader, incluindo erros específicos no código GLSL.

---
### Vertex Shader

Sua principal função é calcular a posição final de um vértice dentro do pipeline gráfico do OpenGL. Ele recebe as coordenadas de um vértice e aplica três transformações: **modelo**, **visão** e **projeção**. Além disso, ele passa a posição do fragmento (`fragPos`) para o **fragment shader**, que usará essa informação para calcular a cor final do fragmento.

### **Entradas do Shader (Inputs)**

* **`layout(location = 0) in vec3 inPosition;`**:

  * Este é o atributo de entrada do vértice. Ele é usado para receber as coordenadas 3D do vértice no espaço de modelagem (ou seja, antes de qualquer transformação). Esse atributo está na localização 0, o que significa que ele é passado para o shader a partir do buffer de vértices do OpenGL.

### **Saídas do Shader (Outputs)**

* **`out vec3 fragPos;`**:

  * Esta variável é a saída do vertex shader. Ela transmite a posição do vértice para o **fragment shader**. Embora o `fragPos` não seja usada diretamente para a cor ou outros cálculos no vertex shader, ela pode ser útil no fragment shader para realizar cálculos de iluminação, por exemplo.
  * **Nota**: Essa variável é transmitida do **vertex shader** para o **fragment shader**. A partir dela, o fragment shader pode usar a posição do vértice para fazer cálculos como iluminação, sombreamento e outros efeitos.

### **Uniforms (Parâmetros de Entrada)**

* **`uniform mat4 model;`**:

  * A **matriz de modelo** (model matrix) é usada para transformar as coordenadas do vértice do espaço de modelagem para o espaço mundial (world space). A transformação pode envolver operações como translação, rotação e escala. Essa matriz é específica para cada objeto na cena.
* **`uniform mat4 view;`**:

  * A **matriz de visão** (view matrix) é responsável por transformar as coordenadas do espaço mundial para o espaço da câmera (view space). Essa matriz representa a posição e orientação da câmera no mundo. Em termos práticos, ela desloca e rota os objetos de modo que a cena seja vista do ponto de vista da câmera.
* **`uniform mat4 projection;`**:

  * A **matriz de projeção** (projection matrix) é usada para transformar as coordenadas do espaço de visão (view space) para o espaço de projeção (clip space), onde a perspectiva é aplicada. Ela pode ser ortográfica ou perspectiva, dependendo da forma como a cena é projetada na tela.

---
### Fragment Shader

O **fragment shader** é usado para renderizar volumes 3D. Ele realiza uma técnica conhecida como **ray marching**, onde um feixe (ray) é lançado a partir da posição da câmera e percorre o volume 3D, amostrando as cores e densidades ao longo do caminho. Dependendo do valor de densidade encontrado, o shader decide como acumular e mostrar a cor resultante para o fragmento (pixel).

Esse shader pode ser configurado para duas maneiras de visualização diferentes, controladas pela variável `viewMode`:

* **Modo Isovalor (viewMode = 0)**: A visualização usa um valor de isovalor (`isovalueLimit`) para definir onde o volume será visível. Somente as áreas com densidade acima de um determinado limite (`isovalueLimit`) são renderizadas com a cor definida em `volumeColor`.
* **Modo Transfer Function (viewMode = 1)**: A visualização é feita utilizando uma **função de transferência**, onde a cor é determinada pela densidade amostrada e pela textura `transferFuncTex`.

### **Entradas do Shader (Uniforms e Inputs)**

* **`uniform sampler3D volumeTex`**: A textura 3D que contém os dados volumétricos. A textura é acessada para obter a densidade do volume em cada ponto.
* **`uniform vec3 cameraPos`**: A posição da câmera no espaço 3D. Utilizada para calcular a direção do feixe de raycasting a partir da câmera.
* **`uniform sampler1D transferFuncTex`**: A textura de função de transferência 1D, usada para mapear as densidades para cores no modo de visualização baseado na função de transferência (`viewMode == 1`).
* **`uniform vec3 volumeScale`**: Fator de escala para ajustar o volume de dados para um espaço de coordenadas 1x1x1. Necessário para garantir que o volume seja mapeado corretamente para a área da textura.
* **`uniform vec3 volumeColor`**: Cor a ser usada no modo isovalor.
* **`uniform float minIsovalueLimit`**: Limite inferior de densidade para o modo isovalor. Somente densidades maiores que esse valor são exibidas.
* **`uniform float maxIsovalueLimit`**: Limite de superior densidade para o modo isovalor. Somente densidades menores que esse valor são exibidas.
* **`uniform int viewMode`**: Define o modo de visualização. Se for `0`, usa o modo isovalor. Se for `1`, usa a função de transferência.
* **`in vec3 fragPos`**: A posição do fragmento (pixel) sendo processado na tela. Esta posição é usada para calcular a direção do feixe de raycasting.

### **Saída do Shader (Cor)**
* **`out vec4 outColor`**: Cor final calculada para o fragmento, que será usada para renderizar o pixel.

### **Constantes**

* **`STEP_SIZE`**: O tamanho do passo utilizado para percorrer o volume durante o raycasting. Isso controla a resolução da amostragem ao longo do feixe. Valores menores podem produzir resultados mais precisos, mas podem ser mais lentos.
* **`ALPHA_THRESHOLD`**: O limiar de opacidade (alfa). O raycasting é interrompido quando a opacidade acumulada atinge ou excede esse valor. Isso ajuda a otimizar o desempenho, evitando a necessidade de continuar a amostragem quando o volume já está completamente "opaco".

### **Funções Auxiliares**

#### 1. **`transferFunction(float density)`**

Essa função utiliza a textura `transferFuncTex` para mapear a densidade a uma cor. A densidade é o valor extraído da textura 3D (`volumeTex`) para o ponto correspondente no volume.

* A função recebe a densidade de um ponto do volume e consulta a textura de função de transferência para determinar a cor a ser usada.
* Ela retorna um `vec4` com a cor e a transparência (alfa) associada a essa densidade.

#### 2. **`intersectBox(vec3 rayOrigin, vec3 rayDir, out float tEnter, out float tExit)`**

Essa função realiza o cálculo de interseção de um feixe (ray) com um cubo unitário.

* **Objetivo**: Determinar onde o feixe (ray) entra e sai do volume, isto é, calcular os pontos de entrada (`tEnter`) e saída (`tExit`) do volume, onde o feixe começa e termina sua travessia.
* A função usa a técnica de cálculo de interseção de feixe com caixa delimitadora (bounding box), normalizando a direção do feixe (`rayDir`) e calculando as interseções nas direções X, Y e Z.

### **Função Principal (`main`)**

A função `main` é onde o algoritmo é implementado:

1. **Cálculo da direção do feixe (ray)**
   A direção do feixe é calculada com base na posição do fragmento (`fragPos`) e na posição da câmera (`cameraPos`).

2. **Interseção com a caixa do volume**
   A função `intersectBox` é chamada para determinar onde o feixe entra e sai do volume. Se o feixe não intersecta o volume, o fragmento é descartado.

3. **Cálculo da cor acumulada**
   O loop percorre o volume, amostrando as densidades ao longo do feixe. Dependendo do `viewMode`, ele usa a cor da função de transferência ou aplica a cor definida por `volumeColor`.

4. **Acumulação de cor e opacidade**
   O código acumula a cor e a opacidade do feixe enquanto ele atravessa o volume. A cada passo, a cor do fragmento é atualizada com base na densidade amostrada, e a opacidade é ajustada com base na fórmula de atenuação.

5. **Condição de parada**
   O loop de raycasting é interrompido se a opacidade acumulada atingir um limiar (`ALPHA_THRESHOLD`), o que melhora o desempenho ao evitar cálculos desnecessários.

---

### 4.2.3 Função de Transferência
---
### Classe `TransferFunction`

A classe `TransferFunction` é responsável pela criação e manipulação da função de transferência usada na visualização 3D. Ela permite definir nós (ou "knots") para as cores e para a transparência, interpolando entre esses nós e criando uma textura OpenGL que pode ser utilizada na renderização.

### Métodos e Atributos

#### **Atributos**

* **`size`**: Tamanho da textura gerada. Define o número de amostras na função de transferência (default é 256).
* **`color_knots`**: Lista de nós que determinam as cores associadas às intensidades.
* **`alpha_knots`**: Lista de nós que determinam a transparência associada às intensidades.
* **`texture_id`**: ID da textura OpenGL gerada para a função de transferência.

#### **Métodos**

* **`__init__(self, size=256)`**: Inicializa a classe com um tamanho de textura e cria listas vazias para os nós de cor e alpha.

* **`add_color_knot(self, r, g, b, intensity)`**: Adiciona um nó de cor à lista `color_knots`. Os nós são classificados pela intensidade (`intensity`), que é o critério de ordenação.

* **`add_alpha_knot(self, alpha, intensity)`**: Adiciona um nó de transparência (alpha) à lista `alpha_knots`. Os nós são classificados pela intensidade.

* **`_interp_knots(self, knots, x, is_color=True)`**: Realiza a interpolação linear entre os nós fornecidos. Dependendo do tipo de nó (cor ou alpha), ele retorna valores interpolados para a cor (RGB) ou a transparência (alpha).

* **`generate_texture_data(self)`**: Gera os dados de textura para a função de transferência. Para cada amostra (baseada em `size`), ele interpola as cores e os valores de alpha e os organiza em um array NumPy com quatro canais (RGBA).

* **`update(self, color_knots=None, alpha_knots=None)`**: Atualiza os nós de cor e alpha e recria a textura se houver alterações. Se a textura já estiver carregada, ela é excluída antes de ser recarregada com os novos dados.

* **`upload_to_gpu(self)`**: Envia os dados da função de transferência para a GPU, criando uma textura OpenGL de 1D.

* **`bind(self, texture_unit)`**: Associa a textura criada a uma unidade de textura específica no OpenGL, permitindo que ela seja utilizada na renderização. Verifica se há nós de cor e alpha antes de fazer o bind.

* **`delete(self)`**: Exclui a textura OpenGL associada à função de transferência, limpando o ID da textura.

* **`get_alpha_knots(self)`**: Retorna os nós de alpha (transparência).

* **`get_color_knots(self)`**: Retorna os nós de cor.
---
### Classe `TransferFunctionManager`

A classe `TransferFunctionManager` atua como um gerenciador para a classe `TransferFunction`. Ela encapsula operações de manipulação de funções de transferência, incluindo a atualização, leitura e escrita de arquivos que contêm as informações de nós de cor e transparência (alpha). Além disso, ela fornece um método para associar a função de transferência a uma unidade de textura no OpenGL.

### Métodos e Atributos

#### **Atributos**

* **`_transfer_function`**: Instância da classe `TransferFunction`. Esse atributo é utilizado para armazenar e manipular a função de transferência.

#### **Métodos**

* **`__init__(self)`**: Inicializa o `TransferFunctionManager` com uma instância da classe `TransferFunction`.

* **`update_transfer_function(self, data: dict)`**: Atualiza a função de transferência com os dados fornecidos em um dicionário `data`. O dicionário deve conter as chaves `color_knots` e `alpha_knots`, que são passadas para o método `update` da classe `TransferFunction`.

* **`read_file(self, filename: str, colors: list)`**: Lê um arquivo de texto contendo os nós de alpha. O arquivo deve ter uma linha para cada nó, onde os nós de alpha são representados por dois valores (intensidade, alpha). A função retorna um dicionário com os nós organizados nas chaves `alpha_knots` e `color_knots`. Sendo que `color_knots` é dado pela lista `colors` recebida como parâmetro e representa o gradiente de cores selecionado na interface.

* **`write_file(self, filename: str)`**: Escreve os nós de cor e alpha da função de transferência em um arquivo de texto. Cada linha de nó de cor contém quatro valores (r, g, b, intensidade) e cada linha de nó de alpha contém dois valores (alpha, intensidade).

* **`bind_transfer_function(self, texture_unit)`**: Faz o bind da função de transferência (instância de `TransferFunction`) a uma unidade de textura específica no OpenGL, chamando o método `bind` da classe `TransferFunction`.

---

### 4.2.4 Camera


---
### Classe `ArcballCamera`
### Classe `ArcballCamera`

A classe `ArcballCamera` implementa uma câmera do tipo "arcball" para permitir a rotação ao redor de um ponto de interesse (target), com controle de rotação e zoom via movimentos do mouse. Ela permite inspecionar uma cena 3D de diferentes ângulos e distâncias. Além disso, essa câmera pode ser manipulada para girar em torno do alvo (via movimento do mouse) e se aproximar ou afastar dele (via rolagem do mouse).

### Métodos e Atributos

#### **Atributos**

* **`target (glm.vec3)`**: O ponto no espaço 3D ao redor do qual a câmera orbita. Este é o ponto de interesse da cena, e a câmera gira em torno dele.
* **`distance (float)`**: A distância atual entre a câmera e o ponto de destino.
* **`yaw (float)`**: O ângulo de rotação horizontal (em graus) da câmera em torno do ponto de destino. Controla a rotação no eixo Y.
* **`pitch (float)`**: O ângulo de rotação vertical (em graus) da câmera. Controla a inclinação da câmera no eixo X.
* **`sensitivity (float)`**: A sensibilidade do mouse para controlar a rotação da câmera. Um valor maior resulta em uma rotação mais rápida.
* **`zoom_speed (float)`**: A velocidade com que a câmera faz zoom para dentro ou para fora. Controla a taxa de mudança da distância quando o usuário rola o mouse.
* **`min_distance (float)`**: A distância mínima que a câmera pode ter em relação ao ponto de destino. Impede que a câmera entre em colisão com o alvo.
* **`max_distance (float)`**: A distância máxima da câmera ao ponto de destino. Limita o alcance de zoom.
* **`up (glm.vec3)`**: O vetor "up" do mundo (normalmente `(0, 1, 0)`) que define a orientação vertical da câmera.
* **`position (glm.vec3)`**: A posição da câmera no espaço 3D, calculada com base na rotação (yaw, pitch) e distância (distance).
* **`view_matrix (glm.mat4)`**: A matriz de visão (view matrix) é calculada com base na posição e na orientação da câmera. Essa matriz é usada para transformar as coordenadas de mundo para o espaço da câmera.

#### **Métodos**

* **`__init__(self, target: glm.vec3, distance: float = 3.0, yaw: float = -135.0, pitch: float = -30.0, sensitivity: float = 0.3, zoom_speed: float = 1.0, min_distance: float = 0.1, max_distance: float = 100.0)`**: Inicializa a câmera com parâmetros fornecidos ou com valores padrão. A posição inicial é calculada com base no `yaw`, `pitch` e `distance` em relação ao `target`.

* **`update_camera(self) -> None`**: Atualiza a posição da câmera e a matriz de visão com base nos ângulos de rotação (`yaw`, `pitch`), na distância (`distance`) e no ponto de destino (`target`).

* **`get_view_matrix(self) -> glm.mat4`**: Retorna a matriz de visão atual da câmera, que é usada em renderizações 3D para converter as coordenadas de mundo para o sistema de coordenadas da câmera.

* **`process_mouse(self, dx: float, dy: float) -> None`**: Processa o movimento do mouse e ajusta os ângulos `yaw` e `pitch` de acordo com os deslocamentos horizontais (`dx`) e verticais (`dy`). A função também limita o valor de `pitch` para evitar problemas de "gimbal lock".

* **`process_scroll(self, scroll_offset: float) -> None`**: Processa a rotação do mouse (scroll) e ajusta a distância da câmera em relação ao ponto de destino. Dependendo do valor de `scroll_offset`, a câmera se aproxima ou se afasta, e a distância é limitada pelos valores `min_distance` e `max_distance`.

* **`pan(self, dx: float, dy: float) -> None`**: Permite mover o ponto de destino (target) lateralmente, simulando um movimento de panorâmica. O movimento é feito com base no deslocamento do mouse (`dx`, `dy`), e o fator de ajuste é baseado na distância atual da câmera. A direção do movimento lateral é determinada calculando os vetores locais para a direita e para cima no espaço 3D da câmera.
---

### 4.2.5 Integração com a GUI (Interface Gráfica do Usuário)

Este sistema permite uma interação fluida entre a renderização de volumes 3D e a interface gráfica do usuário, com base em eventos disparados pelas ações do usuário. A renderização em tempo real do volume é atualizada conforme o usuário interage com a GUI, oferecendo uma visualização eficiente e controlada.

A comunicação entre a renderização do volume e a GUI é feita por meio de eventos, usando a classe `Event` e suas subclasses. Aqui estão os principais eventos e suas funções:

* **NHDRLoadedEvent**: Disparado quando um arquivo NHDR é carregado. Contém o caminho do arquivo.
* **RawLoadedEvent**: Disparado quando um arquivo RAW é carregado. Contém o caminho do arquivo.
* **ColorChangedEvent**: Disparado quando o usuário altera a cor de renderização do volume.
* **MinIsovalueChangedEvent**: Disparado quando o usuário altera o valor do limite inferior de isovalor, o que pode alterar a visualização do volume.
* **MaxIsovalueChangedEvent**: Disparado quando o usuário altera o valor do limite superior de isovalor, o que pode alterar a visualização do volume.
* **ViewModeChangedEvent**: Disparado quando o usuário troca o modo de visualização (modo padrão ou transfer function).
* **TransferFunctionImportedEvent**: Disparado quando um arquivo de função de transferência (transfer function) é importado.
* **TransferFunctionExportedEvent**: Disparado quando um arquivo de função de transferência é exportado.
* **TransferFunctionUpdateEvent**: Disparado quando a função de trasferência em uso é modificada ou quando o gradiente de cores selecionado muda.

Esses eventos são gerenciados pela fila de eventos `EventQueue`, que é consumida tanto pelo loop de renderização quanto pelo loop de eventos da GUI.

#### **Interface Gráfica do Usuário (GUI)**

A GUI, construída com **Dear PyGui**, oferece uma interface para que o usuário interaja com o sistema. Ela permite a seleção de arquivos, alteração de parâmetros de visualização, e exportação/importação de funções de transferência. A seguir, explicamos os principais controles da GUI:

* **Carregamento de Arquivos**: O usuário pode selecionar um arquivo NHDR ou RAW, que é carregado no sistema e passado para a renderização.
* **Controle de Cor**: O usuário pode alterar a cor de visualização do volume.
* **Controle de Isovalue**: O usuário pode ajustar os limites inferior e superior do isovalor (usado para alterar a visualização do volume).
* **Funções de Transferência**: O usuário pode definir, editar, importar ou exportar funções de transferência, que são usadas para alterar a forma como os valores de intensidade no volume são mapeados para cores.
* **Controle de Gradiente de Cor**: O usuário pode escolher um gradiente de cores, dentre opções pré-definidas, para utilizar na visualização por função de transferência.

#### Fluxo de Interação entre a GUI e a Renderização

1. **Carregamento de Arquivos**:

   * O usuário clica no botão "Select File" para carregar um arquivo NHDR ou RAW.
   * O evento `NHDRLoadedEvent` ou `RawLoadedEvent` é gerado e empurrado para a fila de eventos (`event_queue`).
   * O loop de renderização consome esses eventos e carrega o volume correspondente.

2. **Alteração de Cor**:

   * O usuário altera a cor da visualização do volume usando o controle de cor na GUI.
   * O evento `ColorChangedEvent` é disparado e passado para a fila de eventos.
   * O loop de renderização consome o evento e aplica a nova cor ao volume.

3. **Alteração de Limite Inferior de Isovalor**:

   * O usuário ajusta o slider de limite inferior de isovalor na GUI.
   * O evento `MinIsovalueChangedEvent` é gerado e enviado para a fila de eventos.
   * O loop de renderização consome o evento e atualiza o valor de limite inferior de isovalor na renderização.

4. **Alteração de Limite Superior de Isovalor**:

   * O usuário ajusta o slider de limite superior de isovalor na GUI.
   * O evento `MaxIsovalueChangedEvent` é gerado e enviado para a fila de eventos.
   * O loop de renderização consome o evento e atualiza o valor de limite superior de isovalor na renderização.

5. **Alteração de Modo de Visualização**:

   * O usuário seleciona o modo de visualização (modo padrão ou função de transferência).
   * O evento `ViewModeChangedEvent` é gerado e enviado para a fila de eventos.
   * O loop de renderização consome o evento e altera o modo de visualização de acordo com o valor.

6. **Importação/Exportação de Funções de Transferência**:

   * O usuário pode importar ou exportar arquivos de funções de transferência através dos botões correspondentes na GUI.
   * Quando o evento de importação ou exportação ocorre, os dados são lidos e a função de transferência é atualizada ou salva no sistema.

7. **Criação e Edição de Funções de Transferência**:
   * O usuário pode definir e editar funções de transferência através de um gráfico em que é permitido adicionar e remover pontos.
   * Quando um ponto é adicionado ou removido, o evento `TranferFunctionUpdateEvent` é gerado e enviado para a fila de eventos.
   * O loop de renderização consome o evento e altera a visualização de acordo com a nova função de transferência definida.

8. **Alteração do Gradiente de Cores Visualização por Função de Transferência**:
   * O usuário pode escolher um gradiente de cores, dentre opções pré-definidas, para utilizar na visualização.
   * Quando um gradiente é selecionado, o evento `TranferFunctionUpdateEvent` é gerado e enviado para a fila de eventos.
   * O loop de renderização consome o evento e altera a visualização de acordo com a nova função de transferência definida.

#### Fluxo de Execução

1. **Início**: A função `main` inicializa a janela OpenGL e a interface gráfica usando o Dear PyGui.
2. **Loop de Renderização**: O loop de renderização continua a ser executado enquanto a janela está aberta. Ele consome eventos da fila e atualiza a renderização com base nas ações do usuário.
3. **Thread de GUI**: A GUI é executada em uma thread separada, permitindo que o usuário interaja com os controles enquanto a renderização continua.

## 5. Sobre o Código 

### 5.1 Linguagem

Este software foi desenvolvido utilizando as liguagens Python e GLSL (para os shaders).

### 5.2 Bibliotecas utilizadas

* Numpy
* Pyglm
* DearPyGUI
* PyOpenGL
* Glfw
* Pynrrd
* Pytest
* Ruff
* Scipy

## 5.3 Testes

* ### Teste unitários
  Foram desenvolvidos testes unitários para as classes responsáveis pela leitura e manipulação dos dados volumétricos, ou seja, `NHDRReader`, `RawReader` e `VolumeNormalizer`.
  Os arquivos de testes devem ser mantidos na pasta `volumetric_viewer\tests` no repositório.

* ### Testes Manuais
  Foram executados testes manuais para verificar o desempenho do sistema com diferentes conjuntos de dados volumétricos.
  Alguns dos datasets utilizados para os testes podem ser encontrados na pasta `volumetric_viewer\tests` do repositório.