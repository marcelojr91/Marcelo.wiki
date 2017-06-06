# GERAR MENSALIDADES

### DESCRIÇÃO
O usuário poderá gerar as mensalidades do aluno enturmado no sistema.

### ATORES
1. Secretários.
2. Funcionários Departamento Financeiro.

### PRE CONDIÇÕES
1. [Aluno Enturmado.](Enturmar-Aluno)

### FLUXO PRINCIPAL
1. Usuário acessa o Financeiro.
2. Sistema exibe lista de Alunos e Responsáveis Financeiros.
3. Usuário pesquisa o aluno desejado.
4. Sistema exibe a tela da ficha financeira do aluno, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO, RESPONSÁVEL ACADÊMICO, TURMA, DADOS BANCÁRIOS.
5. Sistema exibe menu com as seguintes opções: "GERAR MENSALIDADE,CANCELAR MENSALIDADE, EFETUAR PAGAMENTO DE MENSALIDADE, IMPRIMIR RECIBO DE PAGAMENTO, NEGOCIAR MENSALIDADES EM ATRASO".
6. Usuário seleciona a opção "GERAR MENSALIDADE".
7. Sistema válida a regra de negócio RN1.
8. Sistema gera as mensalidades do ano letivo para o aluno selecionado.

### FLUXOS ALTERNATIVOS
**(MENSALIDADES JÁ GERADAS)
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe Mensalidades geradas para o aluno".
3. Sistema exibe mensagem "Deseja efetuar a [impressão do carnê](imprimir-carnê) ou [enviar carnê por email](enviar-carnê-por-email) ?

### ESTRUTURA DE DADOS
**(GERAR MENSALIDADE)
1. NOME DA INSTITUIÇÃO.
2. CNPJ DA INSTITUIÇÃO.
3. DADOS BANCÁRIOS DA INSTITUIÇÃO.
4. ALUNO.
5. RESPONSÁVEL FINANCEIRO.
6. DATA.
7. CURSO.

### REGRAS DE NEGÓCIO
(RN1)(VALIDAR SE MENSALIDADES JÁ FORAM GERADAS)
* O sistema não deve permitir gerar novas mensalidades se anteriormente já foram geradas.