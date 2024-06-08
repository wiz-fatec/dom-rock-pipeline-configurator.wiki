<h1 align="center">SPRINT 02</h1>
<h2 align="center">📅 15/04/2024 - 05/05/2024</h2>

<h3 align="left">🎯Objetivos da Sprint 01:</h3>
Desenvoler as funcionalidades para o usuário que possuirá a permissão de acesso "Bronze". Que envolve as funcionalidades de visualizar as configurações feitas pela etapa "Landing Zone" disponíveis para configuração bronze. A configuração da etapa "Bronze" que consiste definição de colunas que compoem o hash e define se a coluna está válida ou não.
<br>
<br>

<h3 align="left">✏️Diagrama de entidade e relacionamento:</h3>

![Modelo Conceitual Sprint 02](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Sprint%2002%20DER.png)
<br>
<h3 align="left">✏️Modelo Lógico:</h3>

![Modelo Lógico Sprint 02](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Modelo%20Lógico%20sprint%2002.png)
<br>

<h3 align="left">🖥Protótipos de telas:</h3>
Iniciamos na tela de listas de configurações "Bronze", a qual puxa todos os arquivos configurados na etapa "Landing Zone", exibindo se o arquivo já foi aprovado ou reprovado pelo usuário de permissão "Bronze". Acessando o arquivo, aparece um modal de resumo da configuração e onde exibe o "Hash" definido pelo usuário e a opção de acessar a tela de configurações. 
Já na tela de configuração, temos a opção de definir quais colunas serão o Hash da configuração e verificará se todas informações da coluna estão corretas para aprovar ou reprovar a configuração da coluna.
Após salvar o arquivo, se ele for aprovado e definido Hash, o status na tela de lista das configurações bronze passa a ser aprovado.
<br>
<br>

### Tela 01 - Listas de configurações Brone:

![Lista de configuração B](https://github.com/wiz-fatec/dom-rock-pipeline-configurator/blob/dev/img/Lista%20config%20bronze.png?raw=true)
* Consegue acessar as configurações feitas na etapa Landing Zone, e verificar se está aprovado ou não.
<br>

### Tela 02 - Modal de resumo da configuração selecionada Bronze:

![Modal configuração B](https://github.com/wiz-fatec/dom-rock-pipeline-configurator/blob/dev/img/Modal%20bronze.png?raw=true)
* Ao clicar em uma configuração já feita na etapa Landing Zone, surge este modal de resumo da configuração já feito, dando a possiblidade de aprovar e verificar quais colunas definem o Hash.
<br>
 
### Tela 03 - Configuração Landing Zone:

![Configuração B](https://github.com/wiz-fatec/dom-rock-pipeline-configurator/blob/dev/img/Config%20Bronze.png?raw=true)
* Possibilita a aprovação ou reprovação da configuração e definir quais colunas farão parte do código hash.
<br>


(em construção)
### 📝Conclusão da Sprint 01:
Nesta sprint não conseguimos atender todos objetivos definidos, devido a falta de um integrante por estar debilitado. Porém as principais atividades foram atendidas com sucesso para o inicio da Pipeline na etapa Landing Zone.
<br>Foram concluídas as ações de upload do arquivo, configuração do arquivo carregado, configuração das colunas do arquivo, persistências desses dados configurados em um banco e visualização das configurações salvas pelo usuário.
<br>Infelizmente a ação de visualização e edição de um arquivo já configurado não foi concluída, gerando assim um desfalque visto em nosso gráfico de Burndown.

### 📉Burndown Sprint 01:

![Burndown Sprint 01](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Brundown%20Sprint%2001.png)