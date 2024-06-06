<h1 align="center">SPRINT 01</h1>
<h2 align="center">📅 25/03/2024 - 14/04/2024</h2>

<h3 align="left">🎯Objetivos da Sprint 01:</h3>
Desenvoler as funcionalidades para o usuário que possuirá a permissão de acesso "Landing Zone". Que envolve as funcionalidades do upload do arquivo CSV, a definição de nome, frequência e origem do arquivo, a configuração sobre as colunas do arquivo (adicioar, remover, tipo de dado da coluna, definir se pode haver dado vazio e descrição), salvar as configurações e por fim visualizar as configurações salvas na etapa "Landing Zone".
<br>
<br>

<h3 align="left">✏️Diagrama de entidade e relacionamento:</h3>

![Modelo Conceitual Sprint 01](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Modelo%20Conceitual%20Sprint%2001.png)
<br>
<h3 align="left">✏️Modelo Lógico:</h3>

![Modelo Lógico Sprint 01](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Modelo%20Lógico.png)
<br>

<h3 align="left">🖥Protótipos de telas:</h3>
Iniciamos na tela de listas de configurações, a qual, caso ainda não tenha nenhuma configuração salva, podemos clicar em "Registrar" para poder acessar a tela de configuração. 
Já na tela de configuração, temos a opção de subir o arquivo clicando no botão de "Upload" e selecionando dos arquivos salvos a opção que queiramos subir para a aplicação.
Logo abaixo encontramos as configurações de "Metadata", onde definimos nome da configuração, periodicidade e origem. E em seguida as configurações das colunas onde podemos adicionar, remover, descrever, atrelar a um tipo de dado e marcar se aquela coluna pode ter campos nulos ou não.
<br>
<br>

### Tela 01 - Listas de configurações Landing Zone:

![Lista de configuração LZ](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Lista%20de%20config%20LZ.png)
* Consegue acessar as configurações já feitas, ou então criar uma nova configuração a partir do botão registrar.
<br>

### Tela 02 - Modal de resumo da configuração selecionada Landing Zone:

![Modal configuração LZ](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Modal%20LZ.png)
* Ao clicar em uma configuração já feita na etapa Landing Zone, surge este modal de resumo da configuração já feito, dando a possiblidade de editar a configuração ou remove-la.
<br>
 
### Tela 03 - Configuração Landing Zone:

![Configuração LZ](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/LZ%20config.png)
* Possibilita o upload do arquivo, define o nome da configuração, prazo de atualização e origem do arquivo, além de configurar as colunas, descrevendo elas, adicionando ou removendo colunas, definindo o tipo de dado da coluna e se é poderá receber valores nulos ou não.
<br>

### 📝Conclusão da Sprint 01:
Nesta sprint não conseguimos atender todos objetivos definidos, devido a falta de um integrante por estar debilitado. Porém as principais atividades foram atendidas com sucesso para o inicio da Pipeline na etapa Landing Zone.
<br>Foram concluídas as ações de upload do arquivo, configuração do arquivo carregado, configuração das colunas do arquivo, persistências desses dados configurados em um banco e visualização das configurações salvas pelo usuário.
<br>Infelizmente a ação de visualização e edição de um arquivo já configurado não foi concluída, gerando assim um desfalque visto em nosso gráfico de Burndown.

### 📉Burndown Sprint 01:

![Burndown Sprint 01](https://raw.githubusercontent.com/wiz-fatec/dom-rock-pipeline-configurator/dev/img/Brundown%20Sprint%2001.png)