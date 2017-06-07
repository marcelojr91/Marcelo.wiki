# IMPRIMIR CARNÊ

### DESCRIÇÃO
Efetuar a impressão das mensalidades geradas no sistema.

### ATORES
1. Secretário
2. Funcionários Departamento Financeiro.
3. Aluno.
4. Responsável Financeiro.

## PRE CONDIÇÕES
1. [Mensalidades.](Gerar-Mensalidades)

### FLUXO PRINCIPAL
1. Usuário acessa o módulo Financeiro.
2. Sistema exibe as seguintes opções: [Gerar Mensalidade](Gerar-Mensalidade), [Imprimir Carnê](Imprimir-Carnê), [Enviar Carnê por Email](Enviar-Carnê-por-Email), [Consolidar Extrato Bancário](Consolidar-Extrato-Bancário), [Cancelar Mensalidade](Cancelar-Mensalidade), [Efetuar Pagamento de Mensalidade](Efetuar-Pagamento-de-Mensalidade), [Imprimir Recibo de Pagamento](Imprimir-Recibo-de-Pagamento), [Negociar Mensalidades em Atraso](Negociar-Mensalidades-Em-Atraso), [Consultar Extrato Financeiro](Consultar-Extrato-Financeiro).
3. Usuário seleciona a opção "Imprimir Carnê".
4. Sistema exibe lista de alunos.
5. Usuário seleciona o Aluno desejado.
6. Sistema exibe a mensagem confirmando a opção "Confirmar a impressão do Carnê das Mensalidades ?".
7. Usuário confirma selecionando "OK".
8. Sistema efetua a validação da RN1. 
9. Sistema exibe mensagem de sucesso "Carnê impresso com sucesso".


### FLUXOS ALTERNATIVOS
**(SEM FOLHA NA IMPRESSORA)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Colocar folha na bandeja da impressora".


### ESTRUTURA DE DADOS
**(IMPRIMIR CARNÊ)**
1. NOME DA INSTITUIÇÃO.
2. CNPJ DA INSTITUIÇÃO.
3. DADOS BANCÁRIOS DA INSTITUIÇÃO.
4. ALUNO.
5. RESPONSÁVEL FINANCEIRO.
5. DATA.
6. CURSO.

### REGRAS DE NEGÓCIO
**(RN1)**(Validar se impressora possui folhas)
* O sistema deverá efetuar a conexão com software da impressora e verificar se há folha na mesma.