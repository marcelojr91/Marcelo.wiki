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
1. Usuário acessa o cadastro de turmas.
2. Sistema exibe as turmas já cadastradas.
3. Usuário seleciona turma em que Aluno está enturmado.
4. Sistema exibe alunos enturmados.
5. Usuário seleciona o Aluno desejado.
6. Sistema exibe menu com opções: Cancelar Matrícula, Transferir Aluno, Efetuar envio de Carnê Por E-mail, Imprimir Carnê das Mensalidades.
7. Usuário seleciona a opção "Imprimir Carnê das Mensalidades".
8. Sistema cadastra novo aluno de acordo com a regra: RN1. 
7. Sistema exibe mensagem de sucesso "Carnê impresso com sucesso".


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