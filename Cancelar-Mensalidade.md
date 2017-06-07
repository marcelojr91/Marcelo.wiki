# CANCELAR MENSALIDADES

### DESCRIÇÃO
Efetuar o cancelamento das mensalidades do aluno.

### ATORES
1. Secretários.
2. Funcionários do Departamento Financeiro.

### PRE CONDIÇÕES
1. [Mensalidades](Gerar-Mensalidade).
2. [Transferência de Turma](Transferir-Aluno).

### FLUXO PRINCIPAL
1. Usuário acessa o módulo Financeiro.
2. Sistema exibe as seguintes opções: [Gerar Mensalidade](Gerar-Mensalidade), [Imprimir Carnê](Imprimir-Carnê), [Enviar Carnê por Email](Enviar-Carnê-por-Email), [Consolidar Extrato Bancário](Consolidar-Extrato-Bancário), [Cancelar Mensalidade](Cancelar-Mensalidade), [Efetuar Pagamento de Mensalidade](Efetuar-Pagamento-de-Mensalidade), [Imprimir Recibo de Pagamento](Imprimir-Recibo-de-Pagamento), [Negociar Mensalidades em Atraso](Negociar-Mensalidades-Em-Atraso), [Consultar Extrato Financeiro](Consultar-Extrato-Financeiro).
3. Usuário seleciona a opção "Cancelar Mensalidades".
4. Sistema exibe lista de Alunos e Responsáveis Financeiros.
5. Usuário seleciona o aluno desejado.
6. Sistema exibe a tela da ficha financeira do aluno, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO, RESPONSÁVEL ACADÊMICO, TURMA, DADOS BANCÁRIOS.
7. Sistema cancela as mensalidades para o aluno selecionado de acordo com as regras de negócio RN1 e RN2.
8. Sistema exibe mensagem de sucesso "Mensalidades Canceladas com sucesso! Deseja [Gerar as Novas Mensalidades](Gerar-Mensalidade)?"

#### FLUXOS ALTERNATIVOS
 **(Pendência Financeira)**
 1. Sistema valida regra de negócio RN1.
 2. Sistema exibe mensagem "Responsável Acadêmico possui pendências financeiras, deseja [Negociar as Mensalidades em Atraso ](Negociar-Mensalidades-em-Atraso) ?"
 
**(Pendência com Biblioteca)**
1. Sistema valida regra de negócio RN2.
2. Sistema exibe mensagem "Aluno possui pendências com a Biblioteca".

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
**(RN1)** (Validar pendências financeiras)
- O sistema não deve permitir a transferência do aluno que conste com mensalidades em atraso.

**(RN2)** (Validar pendências com biblioteca)
- O sistema não deve permitir transferência do aluno que conste com pendências de devolução ou pagamento de débitos da biblioteca.