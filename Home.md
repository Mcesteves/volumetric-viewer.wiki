# Visualizador de Dados Volumétricos

## Breve Descrição

Esse software é um visualizador de dados volumétricos cujo principal objetivo é fornecer ao usuário a possibilidade de explorar o dado descobrindo como o volume se distribui em relação a densidade e também testar de forma simples diferentes função de transferência.

Principais funcionalidades:
* Carregamento de arquivos: O sistema possibilita o carregamento de dados volumétricos que estejam salvos em formato NRRD ou em formato RAW.
* Dois modos de visualização: O sistema oferece ao usuário dois modos de visualização, sendo eles: visualização por limitação do isovalor - chamada de "Visualização Default" - e visualização com função de transferência.
* Criação/Edição de funções de transferência: O sistema oferece uma seção onde o usuário consegue definir funções de transferência pela interface, sem precisar abrir um editor de código e escrever. TODO
* Importação de Funções de Transferência: O usuário poderá fornecer ao sistema uma função de trasferência por meio de um arquivo que deverá ser salvo com a extensão *tfl.
* Exportação de Funções de transferência: O usuário poderá salvar as funções de transferência que construir usando o editor em arquivos de extensão *tfl. TODO

Esse programa foi concebido para atender estudantes e pesquisadores iniciantes na área de computação gráfica e visualização de dados que queiram uma ferramenta simples para explorar dados volumétricos e entendê-los melhor.
O projeto foi desenvolvido como uma atividade de estudo e aplicação de conceitos, algoritmos e técnicas de renderização volumétrica, tendo em vista um possível tema para dissertação de mestrado na área de computação gráfica e tendo como objetivo desenvolver um software para aplicar tais estudos.
Como resultado foi obtido um protótipo que utiliza a técnica de Raymarching para a renderização volumétrica e aplica otimizações como early-ray termination.

Vale ressaltar aos usuários que, apesar de funcional, a qualidade de renderização dos volumes, pricipalmente na visualização com função de transferência, apresenta alguns problemas de clareza, principalmente em datasets com muitos ruídos e com muita sobreposição de isocurvas. 
Logo, ainda há muito espaço para melhorias, uma vez que o projeto foi baseado em um estudo inicial de conceitos de renderização volumétrica e as técnicas aplicadas não foram as correspondentes ao estado da arte da área. Entretanto, espero que ele auxilie pessoas que estão iniciando seus estudos nesse tema a entenderem melhor a natureza dos dados volumétricos, assim como desenvolvê-lo me auxiliou.

## Visão de Projeto

### Cenário Positivo 1

Ana está estudando computação gráfica. Ela está querendo visualizar um conjunto de dados volumétricos para decidir qual volume acha mais interessante de usar para seus estudos. Ela carrega um modelo de um dataset de uma lagosta no visualizador. Ela se surpreender ao ver que o modelo carregado parece um cilindro. Ela modifica o isovalor mínimo visualizado no software. Ela vê que a imagem renderizada se modifica e vai revelando um modelo interno ao cilindro. Ela encontra um isovalor em que a visualização da lagosta fica bem clara. Ela rotaciona e dá zoom no modelo para vê-lo melhor e escolhe trabalhar com ele.

### Cenário Positivo 2

Ana está estudando computação gráfica. Ela está querendo visualizar um dataset que tenha estruturas sobrepostas interessantes. Ela decide testar o dataset de um dente. Ela quer saber se nesse dataset seria possível visualizar estruturas internas do dente. Ela carrega o modelo no visualizador. Ela modifica o isovalor mínimo visualizado no software. Ela vê que a imagem renderizada se modifica e vai revelando o dente e algumas de suas estruturas internas. Ela encontra alguns isovalores em que a visualização de algumas estruturas parece mais isolada. Ela muda o modo do visualizador para visualizar utilizando função de transferência. A partir dos isovalores que ela encontrou, ela define uma função de trasnferência em um arquivo de texto na estrutura pedida pelo programa e salva com a extensão ".tfl". Ela importa a função de transferência que criou para o visualizador. Ela vê que algumas das estruturas internas ficaram mais visíveis. Com esse resultado ela vê que o dataset realmente revela estruturas internas interessantes e decide trabalhar com esse dataset para explorá-lo melhor.

### Cenário Negativo 1

Ana está estudando computação gráfica. Ela está querendo visualizar um conjunto de dados volumétricos para decidir qual volume acha mais interessante de usar para seus estudos. Ela abre a janela de seleção de arquivos, mas não encontra o arquivo que quer carregar, apesar de ele estar em sua máquina. Ao olhar com mais atenção, ela percebe que há uma restrição de formatos de arquivo aceitas. Ana vê que nenhum de seus modelos está no formato pedido e desiste de visualizá-los.

### Cenário Negativo 2

Ana está estudando computação gráfica. Ela está querendo visualizar um dataset que tenha estruturas sobrepostas interessantes. Ela decide testar o dataset de um dente. Ela quer saber se nesse dataset seria possível visualizar estruturas internas do dente. Ela carrega o modelo no visualizador. Ela modifica o isovalor mínimo visualizado no software. Ela vê que a imagem renderizada se modifica e vai revelando o dente e algumas de suas estruturas internas. Ela tenta encontrar alguns isovalores em que a visualização de algumas estruturas pareça mais isolada, mas o dataset parecer ter muito ruído. Sem isovalores bem difinidos, ela muda o modo do visualizador para visualizar utilizando função de transferência. Ela define uma função de transferência um pouco "às cegas" em um arquivo de texto na estrutura pedida pelo programa e salva com a extensão ".tfl". Ela importa a função de transferência que criou para o visualizador. Ela vê que mesmo com a função de transferência, nenhuma estrutura interna é revelada e a visualização continua bem ruim e com muito ruído. Ana fica frustrada por não conseguir visualizar os dados mesmo após o esforço de definir uma função de transferência. Ana desiste do dataset.

## [Documentação Técnica do Projeto](Documentação-Técnica-do-Projeto)

## [Manual de Utilização para Usuários Contemplados](Manual-de-Utilização-para-Usuários-Contemplados)