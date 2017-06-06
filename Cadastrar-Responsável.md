# Cadastrar Responsável

### DESCRIÇÃO
Efetuar o cadastro do Responsável financeiro do acadêmico.

### ATORES
1. Secretário.

### PRE CONDIÇÕES
1. [Aluno](Cadastrar-Aluno).

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de alunos.
2. Sistema exibe os alunos já cadastrados.
3. Usuário seleciona o aluno desejado.
4. Sistema exibe a tela de cadastro do aluno.
5. Usuário seleciona opção "Incluir Responsável do Acadêmico".
6. Sistema exibe a tela de cadastro de Responsável Acadêmico, com os seguintes campos: NOME, IDADE, CPF, ENDEREÇO, SEXO, PROFISSÃO, ESTADO CIVIL, DADOS BANCÁRIOS.
7. Usuário preenche os dados solicitados.
8. Sistema cadastra o Responsável do Acadêmico de acordo com a regra: RN1.
9. Sistema exibe mensagem de sucesso "Responsável Acadêmico salvo com sucesso".

### FLUXOS ALTERNATIVOS
**(Nome e CPF de Responsável Acadêmico duplicado)**
1. Sistema valida regra de negócio RN1.
2. Sistema exibe mensagem "Já existe Responsável Acadêmico com o mesmo Nome e CPF".


### ESTRUTURA DE DADOS
**(RESPONSÁVEL ACADÊMICO)**
1. NOME.
2. IDADE.
3. CPF.
4. ENDEREÇO.
5. SEXO.
6. PROFISSÃO.
7. ESTADO CIVIL.
8. DADOS BANCÁRIOS.
9. E-MAIL.

### REGRAS DE NEGÓCIO
**(RN1)** (Validar o Nome e CPF do Responsável Acadêmico).
- O sistema não deve permitir o cadastro de Responsável Acadêmico com um Nome e CPF já existente.
