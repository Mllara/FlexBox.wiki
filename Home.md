Por padrão os elementos ficam no canto esquerdo-superior de forma vertical

display: flex

**1 propriedade:**

-flex-direction: vai definir qual é o eixo principal dos elementos, por padrão é rox (linha),

-flex-direction: row-reverse (inverte os elementos na linha)

-flex-direction: column (em forma de coluna)

-flex-direction: column-reverse (muda o sentido da coluna)

**2 propriedade ** - após decidir a primeira, esta 2 propriedade vai servir para alinhar os elementos ao longo do eixo principal.

justify-content

-justify-content: flex-start; faz com que os elementos vão para o início do eixo principal (horizontal - esquerda)

-justify-content: flex-end ; os elementos vão para o lado direito da página

-justify-content: center;

-justify-content: space-between; vai distribuir os elementos ao longo do eixo principal, colocando o primeiro elemento sempre no início do eixo, o ultimo no final, e os outros entre estes espaços

-justify-content: space-around: coloca espaço entre os elementos e por fora deles

**3 propriedade: **: alinhar os elementos no eixo vertical

align-items

-align-items: flex-start; vai alinhar os elementos no inicio do eixo (em cima)

-align-items: flex-end; 

-align-items: center: ficará ao centro

-align-items: stretch; pegam todo o espaço disponivel;

-align-items: baseline; fica tipo escadinha

4 propriedade: 

flex-wrap:

-flex-wrap: nowrap: é o padrão. vai colocar tudo em uma linha

-flex-wrap: wrap; dá a liberdade do flexbox de mudar uma linha sem deformar o conteudo para caber na linha


5 propriedade: alinhar o exto que está em mais de uma linha, alinahar no perpendicular

align-content

-align-content; flex-start; agrupa as linhas no inicio

-align-content: flex-end; agrupa as linhas abaixo

-align-content: center; agrupa ao centro

-align-content: space-between;

-align-content: space-arround;

**6 propriedade:**

gap, row-gap e column-gap:

gap: 20px... coloca o espaço entre os elementos ao lado e abaixo

pode ser também:

gap: 10px 30px: 10 entre as linhas e 30 entre as colunas

row-gap: distancia entre as linhas

column-gap: espaço entre as colunas





