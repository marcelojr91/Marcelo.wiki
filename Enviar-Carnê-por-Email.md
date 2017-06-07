# ENVIAR CARNÊ POR EMAIL

### DESCRIÇÃO
Efetuar o envio do carnê das mensalidades por e-mail.

### ATORES
1. Secretários.
2. Funcionários Departamento Financeiro.
3. Aluno.
4. Responsável Financeiro.

## PRE CONDIÇÕES
1. [Mensalidades.](gerar-mensalidade)

### FLUXO PRINCIPAL
1. Usuário acessa o módulo Financeiro.
2. Sistema exibe as seguintes opções: [Gerar Mensalidade](Gerar-Mensalidade), [Imprimir Carnê](Imprimir-Carnê), [Enviar Carnê por E-mail](Enviar-Carnê-por-Email), [Consolidar Extrato Bancário](Consolidar-Extrato-Bancário), [Cancelar Mensalidade](Cancelar-Mensalidade), [Efetuar Pagamento de Mensalidade](Efetuar-Pagamento-de-Mensalidade), [Imprimir Recibo de Pagamento](Imprimir-Recibo-de-Pagamento), [Negociar Mensalidades em Atraso](Negociar-Mensalidades-Em-Atraso), [Consultar Extrato Financeiro](Consultar-Extrato-Financeiro).
3. Usuário seleciona a opção "Enviar Carnê por E-mail".
4. Sistema exibe lista de alunos.
5. Usuário seleciona o Aluno desejado.
6. Sistema exibe campo em branco com a seguinte mensagem: "Digite o E-mail".
7. Usuário digita o E-mail do Aluno/Responsável Financeiro.
8. Sistema exibe a mensagem confirmando a operação"Confirmar o envio do Carnê para o E-mail digitado ?".
9. Usuário confirma selecionando "OK".
10. Sistema efetua a validação da RN1. 
11. Sistema exibe mensagem de sucesso "Carnê enviado com sucesso".


### FLUXOS ALTERNATIVOS
**(E-MAIL INVÁLIDO)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Favor conferir, e-mail incorreto".


### ESTRUTURA DE DADOS
**(ENVIAR CARNÊ POR E-MAIL)**
1. NOME DA INSTITUIÇÃO.
2. CNPJ DA INSTITUIÇÃO.
3. DADOS BANCÁRIOS DA INSTITUIÇÃO.
4. ALUNO.
5. RESPONSÁVEL FINANCEIRO.
6. CURSO.
7. DATA VENCIMENTO.
8. E-MAIL.

### REGRAS DE NEGÓCIO
**(RN1)**(Validar se e-mail existe)
* O sistema deverá verificar se e-mail digitado existe.