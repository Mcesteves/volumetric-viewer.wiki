### **Para Carregar um Arquivo NHDR ou Raw**

**Passo 1:** Clique no botão **"Select File..."** localizado na seção **Volume Uploading** da interface.

**Passo 2:** Uma janela de diálogo será aberta, permitindo que você navegue até o arquivo desejado.

**Passo 3:** Selecione o arquivo **NHDR** ou **Raw** e clique em **Abrir**.

**Passo 4:** O caminho do arquivo será exibido no campo **Volume Data File**. O sistema irá automaticamente identificar o tipo do arquivo carregado (NHDR ou Raw) e processá-lo.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: Arquivo inválido:**
Se o arquivo que você quer visualizar não for válido, ou seja, não é .nhdr ou .raw, o arquivo não aparecerá na janela de seleção.
**Então faça:** Verifique o tipo de arquivo antes de selecioná-lo e tente novamente.
**Ou**: O arquivo selecionado não corresponde a nenhum formato reconhecido e não será possível visualizá-lo no programa.

---

### **Para Alterar o Modo de Visualização**

**Passo 1:** Na seção ***Select View Mode***, escolha entre ***Default View*** ou ***Transfer Function View***.

**Passo 2:** A interface será atualizada para mostrar a visualização correspondente.

>  **Alternativa:**
>  Se você estiver em **Transfer Function View** e deseja retornar para **Default View**, basta selecionar a primeira opção. O modo de visualização será alternado instantaneamente.

### **Para Ajustar a Cor no modo *Default View***

**Passo 1:** Na seção ***Color***, seleciona a cor desejada na roda de cores.A cor será aplicada automaticamente. 

> **Alternativa:**
> Se você quiser ajustar a cor sem utilizar a roda de cores, é possível utilizar as caixas de texto R,G,B logo abaixo e digitar o rgb do valor desejado.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C2: Valores além do limite rgb:**
Se valores fora do intervalo 0 a 255 forem fornecidos, eles serão automaticamente ajustados para dentro do intervalo. Ou seja valores menores que zero serão lidos como 0 e valores superiores a 255 serão lidos como 255.
**Então faça:** Sempre mantenha os valores fornecidos manualmente entre 0 e 255.

---

### **Para Ajustar o Limite Inferior de Isovalor**

**Passo 1:** Na seção ***Isovalue Inferior Limit***, mova o slider para o valor desejado entre 0 e 255. O novo valor será automaticamente aplicado.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: Valor pretendido é superior ao limite superior:**
Se o slider for posicionado em um valor maior do que o atual limite superior estabelecido, o slider automaticamente será posicionado no mesmo valor definido para o limite superior.
**Então faça:** Reposicione o limite superior para um valor acima ou igual ao pretendido para o limite inferior e tente ajustar o limite inferior novamente.

---
### **Para Ajustar o Limite Superior de Isovalor**

**Passo 1:** Na seção ***Isovalue Superior Limit***, mova o slider para o valor desejado entre 0 e 255. O novo valor será automaticamente aplicado.

**Condição Prevista C1: Valor pretendido é inferior ao limite inferior:**
Se o slider for posicionado em um valor menor do que o atual limite inferior estabelecido, o slider automaticamente será posicionado no mesmo valor definido para o limiteinferior.
**Então faça:** Reposicione o limite inferior para um valor abaixo ou igual ao pretendido para o limite superior e tente ajustar o limite superior novamente.

---

### **Para Importar uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Clique no botão ***Import Transfer Function***.

**Passo 2:** Uma janela de diálogo será aberta. Navegue até o arquivo .tfl que deseja importar e selecione-o.

**Passo 3:** O arquivo será carregado e a função de transferência será aplicada automaticamente.


#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: Arquivo .tfl não encontrado ou inválido:**
Se o arquivo que você quer importar importar não é válido, ou seja, não tem extensão .tfl, ele não aparecerá na caixa de seleção.
**Então faça:** Verifique se o arquivo tem a extensão .tfl, se não tiver, tente salvá-lo com essa extensão.

---

### **Para Exportar uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Clique no botão ***Export Transfer Function***.

**Passo 2:** Uma janela de diálogo será aberta, permitindo que você escolha o local onde deseja salvar o arquivo.

**Passo 3:** Insira o nome desejado para o arquivo .tfl e clique em **Salvar**.

**Passo 4:** O sistema irá salvar a função de transferência no local especificado e confirmará a exportação.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: Falha ao salvar o arquivo ou cancelar a operação:**
**Então faça:** Verifique se o caminho de salvamento está correto e se há permissões para gravar no local desejado.
**Ou ocorreu porque** : O processo de salvamento foi interrompido ou a operação foi cancelada.

---

### **Para Adicionar Pontos a uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Clique no gráfico com o botão esquerdo do mouse para adicionar pontos.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: O clique não adicionou nenhum ponto:**
**Então faça:** Verifique se o lugar onde você está clicando está dentro do limite previsto para a função de transferência, ou seja, 0  < x < 255 e 0 < y < 1.0.

**Ou faça**: Verifique se onde você clicou, já não existe um ponto. Tente de novo.

---

### **Para Remover Pontos de uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Clique no gráfico com o botão direito do mouse para remover pontos.

#### **Exceções ou Potenciais Problemas:**

**Condição Prevista C1: O clique não removeu nenhum ponto:**
**Então faça:** Verifique se o lugar onde você está clicando tem realmente um ponto. Tente de novo.

---

### **Para Remover Todos os Pontos de uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Clique no botão ***Clear Points***.

---

### **Para Escolher o Gradiente de Cores de uma Função de Transferência no modo *Transfer Function View***

**Passo 1:** Escolha um dos "radio buttons" correspondentes a um dos gradientes exibidos na interface.