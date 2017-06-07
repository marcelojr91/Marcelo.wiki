# GERAR MENSALIDADES

### DESCRIÇÃO
Efetuar a geração das mensalidades do aluno enturmado no sistema.

### ATORES
1. Secretários.
2. Funcionários Departamento Financeiro.

### PRE CONDIÇÕES
1. [Aluno Enturmado.](Enturmar-Aluno)

### FLUXO PRINCIPAL
1. Usuário acessa o módulo Financeiro.
2. Sistema exibe as seguintes opções: [Gerar Mensalidade](Gerar-Mensalidade), [Imprimir Carnê](Imprimir-Carnê), [Enviar Carnê por Email](Enviar-Carnê-por-Email), [Consolidar Extrato Bancário](Consolidar-Extrato-Bancário), [Cancelar Mensalidade](Cancelar-Mensalidade), [Efetuar Pagamento de Mensalidade](Efetuar-Pagamento-de-Mensalidade), [Imprimir Recibo de Pagamento](Imprimir-Recibo-de-Pagamento), [Negociar Mensalidades em Atraso](Negociar-Mensalidades-Em-Atraso), [Consultar Extrato Financeiro](Consultar-Extrato-Financeiro).
3. Usuário seleciona a opção "Gerar Mensalidades".
4. Sistema exibe lista de Alunos e Responsáveis Financeiros.
5. Usuário seleciona o aluno desejado.
6. Sistema exibe a tela da ficha financeira do aluno, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO, RESPONSÁVEL ACADÊMICO, TURMA, DADOS BANCÁRIOS.
7. Sistema válida a regra de negócio RN1.
8. Sistema gera as mensalidades do ano letivo para o aluno selecionado.
9. Sistema exibe mensagem de sucesso "Mensalidades geradas com sucesso! Deseja [Imprimir o Carnê](Imprimir-Carnê) ou [Enviar o Carnê por E-mail](Enviar-Carnê-por-Email) ?"

### FLUXOS ALTERNATIVOS
**(MENSALIDADES JÁ GERADAS)
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe Mensalidades geradas para o aluno".
3. Sistema exibe mensagem "Deseja efetuar a [impressão do carnê](imprimir-carnê) ou [enviar carnê por email](enviar-carnê-por-email) ?

### ESTRUTURA DE DADOS
**(GERAR MENSALIDADE)**
1. NOME DA INSTITUIÇÃO.
2. CNPJ DA INSTITUIÇÃO.
3. DADOS BANCÁRIOS DA INSTITUIÇÃO.
4. ALUNO.
5. RESPONSÁVEL FINANCEIRO.
6. CURSO.
7. DATA DE VENCIMENTO.

### REGRAS DE NEGÓCIO
**(RN1)** (VALIDAR SE MENSALIDADES JÁ FORAM GERADAS)
* O sistema não deve permitir gerar novas mensalidades se anteriormente já foram geradas.